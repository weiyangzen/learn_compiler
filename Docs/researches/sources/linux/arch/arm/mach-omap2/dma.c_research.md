# Research: sources/linux/arch/arm/mach-omap2/dma.c

## Purpose
This file provides OMAP2+ system DMA integration data and one-time initialization. It defines the register map consumed by the generic OMAP DMA driver, computes SoC-specific errata flags, and populates platform data used during DMA driver bring-up.

## Important APIs/Data Structures
Important data structures are `reg_map[]`, which describes DMA register offsets and strides; `dma_attr`, a `struct omap_dma_dev_attr`; and the exported `struct omap_system_dma_plat_info dma_plat_info`. The one executable entry point is `omap2_system_dma_init()`, registered via `omap_arch_initcall`.

## Control Flow
`configure_dma_errata()` inspects the CPU class and revision and accumulates errata flags like `DMA_ERRATA_IFRAME_BUFFERING`, `DMA_ERRATA_i541`, and `DMA_ROMCODE_BUG`. `omap2_system_dma_init()` stores those errata in `dma_plat_info`, installs a legacy DT slave map on OMAP24xx, adjusts capability flags based on SoC family and security type, and returns success. The initcall ensures this happens during architecture initialization.

## Dependencies
It depends on Linux DMA and OF APIs, `linux/omap-dma.h`, and local `soc.h` and `common.h`. The exported `dma_plat_info` is referenced elsewhere through `common.h`.

## Integration Points
The generic OMAP DMA driver consumes `dma_plat_info`, including the register map, capability flags, errata mask, and optional slave-map compatibility data. The machine layer uses the initcall to ensure the data is ready before DMA clients probe.

## Risks
Errata selection is the core risk. The behavior depends on precise revision checks and device-type distinctions, so mistakes can either miss required workarounds or enable unnecessary ones. The file also preserves legacy non-DT slave mappings for OMAP24xx, which is another compatibility-sensitive path.

## Test/Build Signals
Build signals are successful initialization and linkage of `dma_plat_info`. Runtime signals are correct DMA driver behavior on affected SoCs, especially where errata workarounds are required.
