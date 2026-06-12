# Research: sources/linux/drivers/gpu/drm/mediatek/Kconfig

## Purpose
This Kconfig file exposes MediaTek DRM display support and optional DisplayPort/HDMI subdrivers. It defines build prerequisites and helper selections for the core `mediatek-drm` module and related output blocks.

## Important APIs and Data Structures
The main symbol is `DRM_MEDIATEK`, a tristate for MediaTek SoC DRM/KMS with GEM DMA buffer management. Additional symbols include `DRM_MEDIATEK_DP`, hidden `DRM_MEDIATEK_HDMI_COMMON`, `DRM_MEDIATEK_HDMI`, and `DRM_MEDIATEK_HDMI_V2`.

## Control Flow
Selecting `DRM_MEDIATEK` allows the Makefile to build the composite `mediatek-drm` object. Selecting HDMI or DP symbols enables their specific object files and helper libraries. The dependency chain prevents the core driver from being offered without DRM, OF, common clocks, MediaTek MMSYS support, and ARM SMCCC or compile-test coverage.

## Dependencies
The core driver depends on `DRM`, `ARCH_MEDIATEK || COMPILE_TEST`, `COMMON_CLK`, `HAVE_ARM_SMCCC || COMPILE_TEST`, `OF`, and `MTK_MMSYS`. It selects DRM client, GEM DMA, KMS, display helper, bridge connector, MIPI DSI, panel, and videomode helpers. HDMI variants select HDMI helper code; DP selects DP helper and AUX bus support.

## Integration Points
The symbols here drive the object selection in `Makefile`. The selected helper libraries match APIs consumed by CRTC, DDP component, DSI/DPI, HDMI, DP, and panel/bridge code in the MediaTek DRM tree.

## Risks
The MediaTek driver spans many SoCs and output blocks, so missing dependencies can produce build failures only for certain combinations. Optional HDMI/DP modules must remain aligned with object lists and exported symbols, especially the CEC driver under `DRM_MEDIATEK_HDMI`.

## Test and Build Signals
Useful signals are `CONFIG_DRM_MEDIATEK=m/y`, HDMI and DP module builds, `COMPILE_TEST` builds on non-MediaTek architectures, and link checks that all selected helper APIs are available.
