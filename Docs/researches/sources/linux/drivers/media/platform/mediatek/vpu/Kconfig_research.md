# Research: sources/linux/drivers/media/platform/mediatek/vpu/Kconfig

## Purpose

This Kconfig file defines the build option for the MediaTek Video Processor Unit driver. The option enables firmware loading and IPI communication support for MT8173-era MediaTek video codec hardware.

## Important APIs/Data Structures

- `config VIDEO_MEDIATEK_VPU` is a tristate symbol named "Mediatek Video Processor Unit".
- It depends on V4L mem2mem driver support, V4L2 video device support, and either MediaTek architecture or compile-test builds.
- The help text documents that the module is named `mtk-vpu` and supports video decode/encode firmware communication.

## Control Flow

- When selected as built-in or module, the Makefile in the same directory builds `mtk-vpu.o`.
- Other MediaTek codec components can depend on or select firmware transport support through this symbol in the broader Kconfig tree.

## Dependencies

- `V4L_MEM2MEM_DRIVERS` and `VIDEO_DEV` ensure relevant media infrastructure exists.
- `ARCH_MEDIATEK || COMPILE_TEST` restricts normal builds to MediaTek systems while allowing compile coverage elsewhere.

## Integration Points

- Gates compilation of `mtk_vpu.c`, which exports VPU IPI, firmware loading, capability, watchdog, and DM mapping helpers.
- Supports codec drivers that use the legacy VPU firmware transport rather than SCP.

## Risks

- The help text is specific to MT8173; newer platforms using SCP may not be covered by this option.
- If codec drivers are enabled without compatible firmware transport, probe can defer or fail.
- Compile-test builds may expose missing dependencies because hardware-only assumptions are relaxed.

## Test/Build Signals

- `CONFIG_VIDEO_MEDIATEK_VPU=m` should produce the `mtk-vpu` module.
- `CONFIG_VIDEO_MEDIATEK_VPU=y` should link the platform driver into the kernel.
- Kconfig dependency tests should verify the symbol is unavailable without V4L2 video and mem2mem support.
