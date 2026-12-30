# Lepton standalone（ROCKNIX SM8550）

本目录与 `/storage/lepton` 保存同一份恢复记录。目标是在没有构建工作区、没有上游
仓库的情况下，仍能恢复当前 Android 11 + Mesa/Turnip 构建配置和
standalone 运行方式。

## 1. Mesa 构建配置

`patches/0001-mesa-freedreno-turnip.patch` 来自原 Apple Container 工作区的真实 diff，
包含：

- `BOARD_MESA3D_VULKAN_DRIVERS := freedreno`
- `BOARD_MESA3D_GALLIUM_DRIVERS := freedreno`
- 把 EGL/GLES、libgallium 和 vulkan.freedreno 加入 `PRODUCT_PACKAGES`
- Rosetta 下 `WITH_DEXPREOPT := false`；boot image 由 GitHub CI 的 `package.yml` 生成

当前 release 已包含这些改动，不需要为了运行重新构建 AOSP。

从零恢复构建环境时，在 Lepton fork 根目录执行（2026-12-10 起构建目录为
`image-11`，设备树在仓库内 `image-11/android_device_valve_lepton`，不再是子模块）：

```bash
git apply --directory=image-11/android_device_valve_lepton \
  patches/0001-mesa-freedreno-turnip.patch

# buildscripts/copy_vendored_projects.sh 会复制到实际构建目录；手工增量续跑则自行复制：
cp image-11/android_device_valve_lepton/lepton_arm64_only/BoardConfig.mk \
   image-11/output/device/valve/lepton/lepton_arm64_only/BoardConfig.mk
cp image-11/android_device_valve_lepton/lepton_arm64_only/lineage_lepton_arm64_only.mk \
   image-11/output/device/valve/lepton/lepton_arm64_only/lineage_lepton_arm64_only.mk
```

注意补丁通过 `--directory` 应用到 `image-11/android_device_valve_lepton`，补丁中的
路径是 `lepton_arm64_only/...`。原生 x86_64 构建可不做 Rosetta 的 dexpreopt  workaround；
本补丁保留了当前 Apple Container 的可复现配置。

Mac 构建环境可用时，可通过 ssh 访问。当前不要求
重新构建，也不依赖 Mac 中的未提交文件。

## 2. standalone 运行配置

`LEPTON_STANDALONE=1` 会跳过 SteamOS 专用的 Steam/SteamVR 挂载、Fossilize、
mDNS 和 Perfetto，并设置 Lepton 自有日志目录。ADB、Turnip、输入设备、存储和网络
保持启用。standalone 与非 standalone 都保留原 `init.rc`、`atrace.rc` 以及
debugfs/tracing 挂载。曾用独立 overlay 删除 tracefs 挂载和 tracing 权限操作，
实测会导致 SurfaceFlinger、installd 等系统服务未启动并等待超时，因此该实验未保留。
standalone 的实际精简边界是跳过宿主调试服务和 SteamOS 组件，而不是删除 Android
启动脚本中的内核接口。fork 默认兼容上游行为（0）；设备部署默认启用（1）。

设备日常命令统一使用随 compat_tool 安装的 `lepton-rocknix`。它集中设置 rootful、
内核 overlay、standalone、bridge、bind data、freedreno、日志和显示默认值，启动前还会
按当前 DNS 重建网络与 NAT 规则。ROCKNIX 启动时已固定 Sway scale=1，入口只读取输出
`rect` 来自动适配 2560x1440 或 1920x1080 等分辨率（已包含旋转），不读取或修改 scale；
读取失败回退 2560x1440，density 默认 360。原 `lepton` 命令及其上游默认行为保持不变。

```bash
cd /storage/lepton
./lepton-rocknix start          # 等价于 start dev
./lepton-rocknix attach         # 以下命令也默认使用 dev
./lepton-rocknix logcat
./lepton-rocknix stop
```

同名环境变量仍可覆盖默认值。`LEPTON_ROCKNIX_PREPARE_NETWORK=0` 可跳过启动前的网络
准备，`LEPTON_DISPLAY_WIDTH` / `LEPTON_DISPLAY_HEIGHT` 可覆盖自动检测的分辨率。
需要调试 Vulkan 层、Steam 或 mDNS 时，显式设置 `LEPTON_STANDALONE=0`，或继续使用原
`lepton` 命令。

## 3. DNS 与日志

standalone/bridge 下 Android 的 `ipconfig.txt` 固定使用 `10.0.4.1`，宿主把
UDP/TCP 53 请求 DNAT 到当前上游 DNS。其他网络模式仍可用 `LEPTON_UPSTREAM_DNS`
显式指定直连 DNS；自动检测优先级为默认路由接口的第一个 IPv4 DNS、默认网关、
`1.1.1.1` 兜底。

`net-setup.sh` 保留出站 masquerade、ADB DNAT 和 DNS DNAT。rockdash-core 每 10 秒
检查宿主默认出口、DNS 与现有规则，只有变化或缺失时才重建 `nat-lepton` 私有表；
因此切换局域网后无需重启 Lepton。

默认 `LEPTON_LOGCAT_FILTER=disable`，减少 logd 输出。调试时改：

```bash
export LEPTON_LOGCAT_FILTER=enable
```

## 4. 自包含内容

`/storage/lepton` 同时保存本文件和 `patches/`。恢复所需配置不依赖上游
lepton 仓库，也不需要保留 AOSP 源码或 70 GB 增量构建缓存。
AOSP 全量重建仍需要相应的构建环境；日常使用直接采用已验证的 final rootfs。

## 5. Mesa 与 libdrm 版本来源（image-11）

- Mesa：`weihuoya/android_external_mesa3d` 分支 `lineage-18.1-mesa-26.2.4`（上游
  `mesa-26.2.4` + WayDroid `lineage-18.1` 尚未上游化的两处 Android 补丁）。
- libdrm：`weihuoya/android_external_libdrm` 分支 `lineage-18.1-libdrm-2.4.134`
  （上游 `libdrm-2.4.134` 文件树；WayDroid 原 `2.4.131` 树与上游完全一致，无下游补丁）。
- 版本 pin 在 `image-11/android_vendor_valve/manifest_scripts/manifests-30/16-mesa-libdrm.xml`
  （用 `<remove-project>` + `<project>` 替换 WayDroid 默认 `ghub` 项目并锁定完整 commit；
  `15-lock.xml` 已移除对应的旧 `extend-project`）。WayDroid `lineage-18.1` 分支本身仍是
  Mesa 26.0.8 / libdrm 2.4.131，不要把 `external/mesa` 切回该分支。
- 构建配置仍为 `patches/0001-mesa-freedreno-turnip.patch`（gallium + turnip 均为
  `freedreno`，`WITH_DEXPREOPT := false`），gallium 驱动默认 `freedreno`。
- 改动只作用于 `image-11`；`image-14` 仍使用各自 manifest 中的 `14-lock.xml` 配置。

## 6. 构建、部署与验证规程（rootfs + compat_tool）

### 6.1 构建步骤与通过判据

在已同步到目标 lepton 提交且保留 `image-11/output` 的构建机上（Apple Container 等
amd64/Rosetta 环境必须关闭 dexpreopt，由 CI 生成 boot image）：

1. 将 `manifests-30/*.xml` 复制到 `image-11/output/.repo/local_manifests/`，用
   `repo manifest -o <file>`（不要带 `-r`，避免访问被精简掉的项目工作目录）核对只有
   `external/mesa` 和 `external/libdrm` 的 `name`/`revision` 变化，然后用仓库提交的
   commit 检出这两个目录。`repo sync` 若因换 fork 报 `hooks is different` 或部分克隆
   懒加载 blob 卡死，改用本地 bundle/离线 git fetch + `git checkout --detach <sha>`。
2. 执行 `IMAGE_DIR=<abs path>/image-11 buildscripts/copy_vendored_projects.sh`。
3. 不要增量构建时直接重跑非幂等的 `apply-waydroid-patches`。若上游 rebase 改动了
   `base-patches-30` 补丁，对补丁目录发生变化的每个项目执行：
   `git reset --hard <Manifest revision>`（`repo info <proj>` 中的 `Manifest revision`），
   再按 `cd image-11/output/vendor/extra/waydroid-patches/base-patches-30 && find <proj> -iname '*.patch' | sort -u`
   的顺序逐个 `git am -3`。
   通过判据：每个项目 `git am` 全部成功、`mrev..HEAD` 提交数等于补丁文件数、工作区干净。
4. 运行增量构建（不要在 Mac/Rosetta 上跑 `apply-waydroid-patches` 或开 dexpreopt）：

   ```bash
   source <image-11>/image.conf && export "${BUILD_ENV[@]}"
   cd <image-11>/output
   source build/envsetup.sh && lunch lineage_lepton_arm64_only-userdebug
   bash build/soong/soong_ui.bash --make-mode systemimage vendorimage -j9
   ```

   通过判据：命令退出码为 0；`out/soong/dexpreopt.config` 含 `"DisablePreopt": true`；
   `out/target/product/lepton_arm64_only/installed-files-vendor.txt` 同时包含
   `libgallium_dri`、`libEGL_mesa`、`libGLESv1_CM_mesa`、`libGLESv2_mesa`、
   `vulkan.freedreno`、`gralloc.minigbm_msm`；构建产物
   `out/target/product/lepton_arm64_only/vendor/lib64/hw/vulkan.freedreno.so` 和
   `vendor/lib64/libgallium_dri.so` 中 `strings` 能查到 `Mesa 26.2.4`。
5. `simg2img` 将 `system.img`/`vendor.img` 转为非 sparse 后，运行 staging 打包脚本，
   上传 staging release，并运行 `compat-tool.yml`（`release_tag=compat-tool`）和
   `package.yml`（参数 `staging_tag`、`final_tag`、`compat_tag=compat-tool`、
   `dex2oat_tag`）。若新构建的 framework/ART boot classpath jar 与上次 dex2oat 输入
   的 sha256 不一致，必须先重新生成并上传 `dex2oat-inputs`，再用新 `dex2oat_tag`
   运行 `package.yml`；否则 boot image 的 dex 校验和与 framework 不匹配会导致 zygote
   `ClassNotFoundException` abort。通过判据：`package.yml` 和 `compat-tool.yml` CI
   结论均为 `success`，final release 的 `SHA256SUMS` 中 `rootfs.tar.zst` 摘要与文件一致。

### 6.2 设备部署与验证步骤和通过判据

设备上以 root 操作（先确认 `podman ps -a` 没有非 lepton 业务容器）：

1. 用 `install_final.sh`（`BACKUP=1` 保留临时回滚备份）安装 final rootfs；将本次
   `compat-tool` 对应的 `compat_tool.tar.zst` 解包覆盖到 `/storage/lepton`（`tar -xpf`，
   保留 `images/rootfs`、`bin/` 和 `contexts`）。rootfs 或 framework 变化时必须重跑
   sysbake（见部署文档第 4 节），收尾重新生成 `sysbake.tar.zst` 和 `sysbake.xattrs`。
2. 运行 `verify_device.sh` 和额外版本检查：

   ```bash
   # 期望 rc=0，且 sys.boot_completed=1
   STOP_AFTER=0 ./verify_device.sh
   # 容器内属性与驱动版本
   podman exec lepton-dev getprop ro.hardware.egl          # 期望 mesa
   podman exec lepton-dev getprop ro.hardware.vulkan       # 期望 freedreno
   podman exec lepton-dev getprop ro.hardware.gralloc      # 期望 minigbm_msm
   podman exec lepton-dev dumpsys SurfaceFlinger | grep -E 'GLES:|Mesa'
   # 期望看到 freedreno / Adreno 740 且 Mesa 26.2.4，不是 swiftshader
   podman exec lepton-dev service list | head -1            # 期望 Found N services（N>100）
   strings /storage/lepton/images/rootfs/vendor/lib64/hw/vulkan.freedreno.so | grep -F 'Mesa 26.2.4'
   strings /storage/lepton/images/rootfs/vendor/lib64/libgallium_dri.so | grep -F 'Mesa 26.2.4'
   cmp /storage/lepton/images/rootfs/vendor/lib64/libdrm.so \
       <构建产物 out/target/product/lepton_arm64_only/vendor/lib64/libdrm.so>   # 字节一致
   ```

   通过判据：上述命令全部符合预期；`dumpsys SurfaceFlinger` 的 GLES 行包含
   `Mesa 26.2.4`；`service list` 返回的服务数大于 100；最近 logcat 无
   `FATAL EXCEPTION` 或 `Runtime restart`；第三方 APK 列表与安装前一致。
   全部通过后再删除 `rootfs.backup-*` 回滚备份；失败则保留备份并恢复旧 rootfs。
