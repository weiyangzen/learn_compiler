# Research: sources/linux/drivers/gpu/drm/ingenic/Kconfig

## Purpose
This Kconfig file exposes the DRM/KMS driver for Ingenic SoCs, optional Ingenic IPU support, and the JZ4780-specific DW HDMI adapter.

## Important APIs/Data Structures
The main symbol is `DRM_INGENIC`, depending on MIPS or compile-test, DRM, CMA, OF, and common clock support. Optional nested symbols are `DRM_INGENIC_IPU` and `DRM_INGENIC_DW_HDMI`. The main option selects bridge, client, panel bridge, KMS, display, bridge connector, DMA GEM, regmap, and regmap MMIO helpers.

## Control Flow
Kconfig has no runtime flow. Enabling `DRM_INGENIC` builds the LCD controller DRM driver. Enabling `DRM_INGENIC_IPU` includes IPU support as an extra plane. Enabling `DRM_INGENIC_DW_HDMI` builds the DesignWare HDMI adapter for JZ4780.

## Dependencies
The main driver requires CMA-backed DMA GEM usage, OF, and common clocks. DW HDMI support depends on `MACH_JZ4780` and selects `DRM_DW_HDMI`.

## Integration Points
These symbols drive the Ingenic Makefile. `DRM_INGENIC_IPU` changes both the built object list and runtime component-master behavior in `ingenic-drm-drv.c`.

## Risks
Optional IPU support affects plane topology and component binding; enabling it without corresponding device-tree graph endpoints still falls back to non-component binding. HDMI is tied to JZ4780, so non-JZ4780 builds should not select it.

## Test/Build Signals
`CONFIG_DRM_INGENIC=m/y` should build `ingenic-drm.o`; enabling `CONFIG_DRM_INGENIC_IPU` should add `ingenic-ipu.o`; enabling `CONFIG_DRM_INGENIC_DW_HDMI` should build `ingenic-dw-hdmi.o`.
