# OnePlus 13T LineageOS 24.0 构建 Manifest

面向 OnePlus 13T（`PKX110` / `OP60F5L1` / `paganic`）的非官方 LineageOS 24.0（Android 17）源码构建入口。

本仓库基于官方 [`LineageOS/android`](https://github.com/LineageOS/android) `lineage-24.0` manifest，集成了面向 paganic 的设备树、SM8750 内核/模块、平台框架适配以及 ColorOS 16.0.3.501 OPlusCamera/OppoGallery2 移植仓。`lineage-23.2`（Android 16）分支保留在其原分支中。

## 当前状态与已验证特性

- 分支：`lineage-24.0`
- Android：`17` / 内核：`6.6.144-4k`
- 设备：OnePlus 13T / `PKX110` / `OP60F5L1` / `paganic`
- **Zero-ARB（防回滚安全）**：所有产出镜像 AVB Rollback Index 固定为 `0`，`vendor/oneplus/paganic` 已移除固件/基带镜像及 `AB_OTA_PARTITIONS` 刷写规则，避免触发高通 QFPROM ARB 熔丝或破坏原厂双槽固件。
- **相机与图库移植（ColorOS 16.0.3.501）**：集成 `OPlusCamera` 与 `OppoGallery2`（含 `.501` 缺失的 22 个 ODM 相机算法/视频库修复、SnapHandle ABI 与 BasicTonePhoto 红蓝通道修复、A17 `libui-stock`/`EISLive` 适配、Android 标准 UltraHDR 渲染支持、`OplusComponentPermissions` 签名权限守卫与 SELinux 收紧）。
- **硬件与外设适配**：UDFPS 屏下指纹 / LHBM / AOD ULPA、77 组原厂线性马达波形（`IOplusVibrator` AIDL）、SUPERVOOC/PPS 电流功率上报、Horae 温控联动与 SM8750 `thermal-hal` 温控阈值修复、QTI TEE 回退及 Nix/hermetic `DEPMOD` 编译兼容。

> 注：本快照已在实际设备上完成完整编译、`Zero-ARB` 刷入及开机验证；从全新空目录按本 manifest 完整冷同步并重新构建尚未实测。

## 同步源码

先安装 Google `repo` 工具、`git-lfs` 与 LineageOS 24.0 所需构建依赖，然后执行：

```bash
mkdir -p ~/android/lineage-24.0
cd ~/android/lineage-24.0

repo init \
  -u https://github.com/yankedi/lineageos_manifest_oneplus_pagani.git \
  -b lineage-24.0 \
  --git-lfs \
  --no-clone-bundle

repo sync -c -j$(nproc)
```

> 两个闭源仓库（`vendor/oneplus/paganic` 与 `vendor/oplus/camera`）中超过 100 MB 的 APK / 算法库由 **Git LFS** 托管，请确保同步前已安装并初始化 `git-lfs`（`git lfs install`）。

## Manifest 中的 paganic 项目

| 路径 | 仓库 | 跟踪分支 |
|---|---|---|
| `build/soong` | [`yankedi/android_build_soong`](https://github.com/yankedi/android_build_soong) | `lineage-24.0` |
| `frameworks/av` | [`yankedi/android_frameworks_av`](https://github.com/yankedi/android_frameworks_av) | `lineage-24.0` |
| `frameworks/base` | [`yankedi/oneplus-13T_android_frameworks_base`](https://github.com/yankedi/oneplus-13T_android_frameworks_base) | `lineage-24.0` |
| `frameworks/native` | [`yankedi/android_frameworks_native`](https://github.com/yankedi/android_frameworks_native) | `lineage-24.0` |
| `device/qcom/sepolicy_vndr/sm8750` | [`yankedi/android_device_qcom_sepolicy_vndr`](https://github.com/yankedi/android_device_qcom_sepolicy_vndr) | `lineage-24.0-caf-sm8750` |
| `hardware/qcom-caf/thermal` | [`yankedi/android_hardware_qcom_thermal`](https://github.com/yankedi/android_hardware_qcom_thermal) | `lineage-24.0` |
| `packages/apps/Aperture` | [`yankedi/android_packages_apps_Aperture`](https://github.com/yankedi/android_packages_apps_Aperture) | `lineage-24.0` |
| `device/oneplus/paganic` | [`yankedi/android_device_oneplus_pagani`](https://github.com/yankedi/android_device_oneplus_pagani) | `lineage-24.0` |
| `device/oneplus/sm8750-common` | [`yankedi/android_device_oneplus-13T_common`](https://github.com/yankedi/android_device_oneplus-13T_common) | `lineage-24.0` |
| `hardware/oplus` | [`yankedi/android_hardware_oplus`](https://github.com/yankedi/android_hardware_oplus) | `lineage-24.0` |
| `kernel/oneplus/sm8750` | [`yankedi/android_kernel_oneplus_sm8750`](https://github.com/yankedi/android_kernel_oneplus_sm8750) | `lineage-24.0` |
| `kernel/oneplus/sm8750-modules` | [`yankedi/android_kernel_oneplus-13T_sm8750-modules`](https://github.com/yankedi/android_kernel_oneplus-13T_sm8750-modules) | `lineage-24.0` |
| `kernel/oneplus/sm8750-devicetrees` | [`LineageOS/android_kernel_oneplus_sm8750-devicetrees`](https://github.com/LineageOS/android_kernel_oneplus_sm8750-devicetrees) | `lineage-24.0` |
| `vendor/oneplus/paganic` | [`yankedi/proprietary_vendor_oneplus_pagani`](https://github.com/yankedi/proprietary_vendor_oneplus_pagani) | `lineage-24.0` |
| `vendor/oneplus/sm8750-common` | [`TheMuppets/proprietary_vendor_oneplus_sm8750-common`](https://github.com/TheMuppets/proprietary_vendor_oneplus_sm8750-common) | `lineage-24.0` |
| `vendor/oplus/camera` | [`yankedi/proprietary_vendor_oplus_camera`](https://github.com/yankedi/proprietary_vendor_oplus_camera) | `lineage-24.0` |

## Proprietary blobs 与合规说明

- `vendor/oneplus/paganic` 为针对 Zero-ARB 裁剪过的 `PKX110_16.0.3.501(CN01)` 专用专有文件（不含 `radio/` 固件镜像）。
- `vendor/oplus/camera` 包含移植自 ColorOS 16.0.3.501 的 `OPlusCamera` 与 `OppoGallery2` APK 及其依赖库，并通过 `.gitattributes` 将 `*.apk` 托管于 Git LFS。
- 上述仓库包含 OnePlus、Qualcomm 及第三方算法权利人的闭源二进制文件，仅用于本人及社区研究参考，请遵守原始许可与适用法律。

## 构建

```bash
cd ~/android/lineage-24.0
source build/envsetup.sh
breakfast paganic
mka bacon
```

产物位于 `out/target/product/paganic/`。NixOS 宿主需在包含 FHS / Android 构建依赖的环境中构建。

## 许可证与上游

本 manifest 仓库基于 [`LineageOS/android`](https://github.com/LineageOS/android)（分支基础提交 `913c6ba`），不代表 LineageOS 官方认可或支持；所有子项目继续遵循各自仓库中的许可证。
