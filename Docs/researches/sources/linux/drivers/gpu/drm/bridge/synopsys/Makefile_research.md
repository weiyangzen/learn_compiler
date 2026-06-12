# Research: sources/linux/drivers/gpu/drm/bridge/synopsys/Makefile

## Purpose
This Makefile maps Synopsys DRM bridge Kconfig symbols to the C object files that implement each shared bridge, audio, CEC, and DSI component.

## Important APIs/Data Structures
- `obj-$(CONFIG_DRM_DW_DP) += dw-dp.o`
- `obj-$(CONFIG_DRM_DW_HDMI) += dw-hdmi.o`
- `obj-$(CONFIG_DRM_DW_HDMI_AHB_AUDIO) += dw-hdmi-ahb-audio.o`
- `obj-$(CONFIG_DRM_DW_HDMI_GP_AUDIO) += dw-hdmi-gp-audio.o`
- `obj-$(CONFIG_DRM_DW_HDMI_I2S_AUDIO) += dw-hdmi-i2s-audio.o`
- `obj-$(CONFIG_DRM_DW_HDMI_CEC) += dw-hdmi-cec.o`
- `obj-$(CONFIG_DRM_DW_HDMI_QP) += dw-hdmi-qp.o`
- `obj-$(CONFIG_DRM_DW_MIPI_DSI) += dw-mipi-dsi.o`
- `obj-$(CONFIG_DRM_DW_MIPI_DSI2) += dw-mipi-dsi2.o`

## Control Flow
There is no runtime control flow. Kbuild evaluates each `obj-$()` assignment and compiles the corresponding object into the kernel or module depending on the resolved Kconfig value.

## Dependencies
The Makefile depends on the symbols defined in the same directory's Kconfig and on the corresponding source files existing in the Synopsys bridge directory.

## Integration Points
This file is the build linkage between Kconfig selections and driver/library objects used by platform-specific DRM bridge drivers.

## Risks
Missing or stale object mappings cause selected features to disappear from builds or fail at link time. Split companion modules require their parent library symbols to be selected consistently by Kconfig.

## Test/Build Signals
Build signals are visible in Kbuild output and link results for configurations enabling each `CONFIG_DRM_DW_*` symbol. An allmodconfig or targeted defconfig build would verify that every object mapping resolves.
