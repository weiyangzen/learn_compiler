# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/goya_regs.h

## Purpose
This header is the aggregation point for the Goya register namespace. It collects block-layout metadata and dozens of auto-generated per-block headers into one include surface, then appends a few extra top-level register definitions that do not belong to a narrower unit header.

## Important APIs/data structures
Its main “API” is the include list itself: `goya_blocks.h` plus the individual register and mask headers for MMU, PCIe, PLLs, DMA, MME, TPC, routers, and PSOC units. Within the listed subset, it is the file that ties together `dma_qm_*`, `dma_ch_*`, `dma_macro_*`, `dma_nrtr_*`, `mme1_rtr_*`, `ic_pll_regs.h`, `mc_pll_regs.h`, and `goya_masks.h` dependencies. It also defines several standalone registers such as `mmPCIE_DBI_*`, `mmSYNC_MNGR_*`, and `mmGIC_DISTRIBUTOR__5_GICD_SETSPI_NSR`.

## Control flow
There is no runtime logic, but there is compile-time aggregation flow: include `goya_blocks.h` first, then pull in all per-block register maps, then include a curated set of mask headers, then define a handful of top-level constants. Code that wants broad MMIO visibility can include this one file instead of many narrow ones.

## Dependencies
This header depends on a large collection of sibling headers, only part of which are in scope for this work item. Within the subset, it is the key dependency root: most block-specific reports tie back here as the umbrella include.

## Integration points
`goya_regs.h` is the integration point for any code that programs multiple Goya subsystems together. It is especially relevant for DMA flows that need QMAN, channel, macro, router, and block-map data at once.

## Risks
The main risk is namespace sprawl. Including this file brings in a very large macro surface, which can increase compile dependencies and make accidental symbol collisions or stale assumptions harder to track. It also mixes generated and hand-maintained content, so regeneration of the block headers must preserve the expectations of the manual tail section.

## Test/build signals
Build success is the central signal: this file only works if all referenced headers exist and remain syntactically compatible. Breakage here would cascade widely. Runtime signals are indirect; the standalone top-level registers at the end provide evidence that the aggregated namespace also covers cross-cutting system-management units.
