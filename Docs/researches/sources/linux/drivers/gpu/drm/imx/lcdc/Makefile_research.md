# Research: sources/linux/drivers/gpu/drm/imx/lcdc/Makefile

## Purpose
This Makefile links the i.MX LCDC DRM driver object when its Kconfig symbol is enabled.

## Important APIs/Data Structures
The single build rule is `obj-$(CONFIG_DRM_IMX_LCDC) += imx-lcdc.o`.

## Control Flow
There is no runtime control flow. Kbuild includes `imx-lcdc.o` only when `CONFIG_DRM_IMX_LCDC` is set to built-in or module.

## Dependencies
The rule depends on `DRM_IMX_LCDC` from the local Kconfig file. All source-level dependencies are handled by the C file and Kconfig selections.

## Integration Points
This is the build-system integration point for the LCDC driver, separate from IPUv3 and DCSS i.MX DRM drivers.

## Risks
Any future split of `imx-lcdc.c` into multiple files would require updating this Makefile. As written, there is no composite object name, so the module name follows `imx-lcdc`.

## Test/Build Signals
Enabling `CONFIG_DRM_IMX_LCDC` should add `imx-lcdc.o` to the build and produce the `imx-lcdc` platform driver module or built-in object.
