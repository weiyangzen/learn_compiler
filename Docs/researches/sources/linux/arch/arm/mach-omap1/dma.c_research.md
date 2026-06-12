# Research: sources/linux/arch/arm/mach-omap1/dma.c

## Purpose
OMAP1-specific DMA platform setup layer. It describes the register map, hardware resources, channel capabilities, errata, and slave map needed to instantiate the generic OMAP DMA engine on OMAP1/7xx hardware.

## Important APIs/Data Structures
- `reg_map[]`: maps abstract DMA register identifiers to OMAP1 offsets, strides, and access widths.
- `res[]`: memory and IRQ resources for DMA channels 0-16 plus LCD DMA.
- `omap_system_dma_plat_info dma_plat_info`: function table for register access, channel clearing, capability display, and slave-map handoff.
- `omap1xxx_sdma_map[]`: static `dma_slave_map` entries linking MCBSP, MMC, and UDC endpoints to DMA request numbers.

## Control Flow
- `omap1_system_dma_init()` allocates the system-DMA platform device, ioremaps the controller, populates SoC capability flags, attaches errata and slave-map data, then registers both the low-level system device and the `omap-dma-engine` front-end device.
- Helper functions `dma_read()`, `dma_write()`, `omap1_clear_lch_regs()`, and `omap1_show_dma_caps()` are later called by the generic DMA engine driver.

## Dependencies
- Depends on `tc.h` for register constants and `soc.h` for CPU-family checks.
- Couples directly to the runtime DMA engine implementation in `omap-dma.c` through shared platform data structures and the registered companion device.

## Integration Points
- Supplies the `omap_system_dma_plat_info` consumed by `omap-dma.c` probe.
- Publishes DMA request mappings for MCBSP, MMC, and USB device endpoints used elsewhere in this OMAP1 subset.

## Risks
- The file hard-codes a large amount of channel capability knowledge; a wrong flag or request number breaks consumers far from the source.
- Initialization is multi-stage and allocates both devices plus extra heap state, so error paths must release ioremap and allocated capability data correctly.
- LCD DMA is called out specially in comments, which suggests partial overlap with other display-side code paths.

## Test/Build Signals
- Build signal is successful `arch_initcall` registration of the DMA system/device pair.
- Runtime signals include visible DMA hardware version/capability logs, successful probe of `omap-dma-engine`, and working DMA-backed MCBSP/MMC/UDC transfers.
