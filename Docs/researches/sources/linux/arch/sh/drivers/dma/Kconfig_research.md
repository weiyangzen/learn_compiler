# Research: sources/linux/arch/sh/drivers/dma/Kconfig

## Purpose
Kconfig menu fragment for `sources/linux/arch/sh/drivers/dma/Kconfig` that exposes SuperH chipset or driver options, binding configuration symbols to the corresponding low-level implementation files.

## Important APIs/Data Structures
- Configuration symbols: `SH_DMA`, `SH_DMA_IRQ_MULTI`, `SH_DMA_API`, `NR_ONCHIP_DMA_CHANNELS`, `SH_DMABRG`, `PVR2_DMA`, `G2_DMA`.
- Dependency expressions: `CPU_SH3 || CPU_SH4`, `SH_DMA`, `SH_DMA`, `SH_DMA`, `CPU_SUBTYPE_SH7760`, `SH_DREAMCAST && SH_DMA`, `SH_DREAMCAST && SH_DMA_API`.

## Control Flow
There is no runtime path. `menuconfig` and the Kconfig parser evaluate the declarations top-to-bottom, apply dependency expressions, and emit the configuration symbols that later gate compilation.

## Dependencies
- Declared symbols: `SH_DMA`, `SH_DMA_IRQ_MULTI`, `SH_DMA_API`, `NR_ONCHIP_DMA_CHANNELS`, `SH_DMABRG`, `PVR2_DMA`, `G2_DMA`.
- Dependency predicates: `CPU_SH3 || CPU_SH4`, `SH_DMA`, `SH_DMA`, `SH_DMA`, `CPU_SUBTYPE_SH7760`, `SH_DREAMCAST && SH_DMA`, `SH_DREAMCAST && SH_DMA_API`.

## Integration Points
- Sits between SH board code or platform setup and the DMA clients that request channels through the architecture DMA API.
- Its main integration point is the build/config pipeline rather than runtime call sites.

## Risks
- A small declarative change can silently alter the build graph, leaving features unbuilt or enabling the wrong board/controller combination.
- Because these files gate low-level code, configuration drift often surfaces only as missing symbols or non-booting hardware images.

## Test/Build Signals
- The file is validated indirectly through `menuconfig` visibility and through whether the resulting `CONFIG_` symbols gate the correct source files.
- Build failures after a config change are the clearest sign that dependency expressions or selects no longer match implementation reality.
