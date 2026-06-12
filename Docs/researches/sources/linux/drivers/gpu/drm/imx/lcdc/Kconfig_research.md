# Research: sources/linux/drivers/gpu/drm/imx/lcdc/Kconfig

## Purpose
This Kconfig entry exposes the DRM driver for older Freescale i.MX LCDC display controllers found on i.MX1, i.MX21, i.MX25, and i.MX27.

## Important APIs/Data Structures
The single symbol is `DRM_IMX_LCDC`. It is tristate, depends on DRM and `ARCH_MXC || COMPILE_TEST`, and selects DRM client selection, DMA GEM helper, KMS helper, display helper, and bridge connector support.

## Control Flow
Kconfig has no runtime flow. Enabling `DRM_IMX_LCDC` causes the adjacent Makefile to build `imx-lcdc.o` and ensures helper libraries needed by that simple-pipe DRM driver are selected.

## Dependencies
The option depends on the DRM subsystem and i.MX architecture or compile-test coverage. Its selected helpers match `imx-lcdc.c` usage of simple display pipe, DMA GEM/fbdev, display mode helpers, and bridge connector APIs.

## Integration Points
This symbol controls whether `sources/linux/drivers/gpu/drm/imx/lcdc/imx-lcdc.c` participates in the kernel build. It is independent from the IPUv3 `DRM_IMX` driver and targets a different LCDC hardware generation.

## Risks
Because the driver uses OF bridge discovery, enabling the Kconfig symbol alone is insufficient without compatible device-tree nodes and a downstream bridge/panel. Missing selected helpers would surface as compile failures.

## Test/Build Signals
`CONFIG_DRM_IMX_LCDC=m/y` should compile `imx-lcdc.o`. `COMPILE_TEST` should provide non-MXC build coverage when the DRM dependencies are enabled.
