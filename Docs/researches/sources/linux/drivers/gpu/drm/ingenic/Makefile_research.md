# Research: sources/linux/drivers/gpu/drm/ingenic/Makefile

## Purpose
This Makefile builds the Ingenic DRM driver objects according to the local Kconfig symbols.

## Important APIs/Data Structures
`obj-$(CONFIG_DRM_INGENIC) += ingenic-drm.o` creates the main composite object. `ingenic-drm-y = ingenic-drm-drv.o` always includes the core driver, while `ingenic-drm-$(CONFIG_DRM_INGENIC_IPU) += ingenic-ipu.o` conditionally adds IPU support. `obj-$(CONFIG_DRM_INGENIC_DW_HDMI) += ingenic-dw-hdmi.o` builds the HDMI adapter separately.

## Control Flow
There is no runtime flow. Kbuild links `ingenic-drm-drv.o` and optional `ingenic-ipu.o` into one `ingenic-drm` module/built-in, while HDMI remains its own object.

## Dependencies
The rules depend on `DRM_INGENIC`, `DRM_INGENIC_IPU`, and `DRM_INGENIC_DW_HDMI`. The core driver conditionally references `ingenic_ipu_driver_ptr` when IPU support is enabled, matching the composite object setup.

## Integration Points
This file connects the Kconfig-controlled IPU component into the main Ingenic DRM module and builds the JZ4780 DW HDMI adapter as a separate platform driver.

## Risks
If IPU APIs are referenced without the conditional object, link failures will occur. The HDMI adapter is separate, so shared symbols must come from common DRM/DW HDMI code rather than the Ingenic DRM composite unless explicitly exported.

## Test/Build Signals
A main-driver build should produce `ingenic-drm.o`. With IPU enabled, the final object should include IPU plane/component symbols. With DW HDMI enabled, `ingenic-dw-hdmi.o` should build independently.
