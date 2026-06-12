# Research: sources/linux/drivers/gpu/drm/mxsfb/Makefile

## Purpose
This Makefile maps MXS/i.MX LCDIF Kconfig symbols to the object files that build each DRM driver module.

## Important APIs/Data Structures
It defines `mxsfb-y := mxsfb_drv.o mxsfb_kms.o` and `imx-lcdif-y := lcdif_drv.o lcdif_kms.o`. It adds `mxsfb.o` when `CONFIG_DRM_MXSFB` is enabled and `imx-lcdif.o` when `CONFIG_DRM_IMX_LCDIF` is enabled.

## Control Flow
Kernel kbuild combines each `*-y` object list into its composite module or built-in object. The `obj-$(CONFIG_...)` lines decide whether each composite object is omitted, built-in, or modular based on the Kconfig tristate value.

## Dependencies
It depends on the Kconfig symbols defined in the adjacent `Kconfig` file and on the four source objects named in the composite lists.

## Integration Points
This file is consumed by the parent DRM make hierarchy. It is the build bridge from `DRM_MXSFB` and `DRM_IMX_LCDIF` configuration to their respective driver implementation files.

## Risks
Object list omissions produce link failures for missing driver entry points, while stale object names produce build failures. The two drivers are intentionally separate composites despite sharing the same directory and grouping Kconfig symbol.

## Test/Build Signals
Signals include building with each driver disabled, built-in, and module; verifying `mxsfb.o` contains `mxsfb_drv.o` plus `mxsfb_kms.o`; and verifying `imx-lcdif.o` contains `lcdif_drv.o` plus `lcdif_kms.o`.
