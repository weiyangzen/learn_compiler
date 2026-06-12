# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_macro_regs.h

## Purpose
This file provides the register map for the Goya DMA macro block. It describes the global DMA address-window and credit-control hardware that surrounds the individual DMA engines rather than the per-channel execution state itself.

## Important APIs/data structures
The interface is the `mmDMA_MACRO_*` macro set. Important groups are sixteen LBW range masks and bases, eight HBW range masks and bases split into `49_32` and `31_0` words, hit-block selectors for both bandwidth domains, global `WRITE_EN/WRITE_CREDIT` and `READ_EN/READ_CREDIT`, `SRAM_BUSY`, and four LBW/HBW RAZWI validity/id pairs.

## Control flow
The register layout suggests a policy-programming flow. Firmware or driver code first sets address-range masks and bases, then enables or throttles read/write paths with credit controls, and finally observes busy or RAZWI-related state. There is no per-transfer commit register here; this block configures the environment in which DMA engines operate.

## Dependencies
Field composition depends on `dma_macro_masks.h`. Aggregation into the wider SoC register namespace is done through `goya_regs.h`, while placement and size information come from `goya_blocks.h`, which also shows a substantial set of associated monitoring sections for the DMA macro block.

## Integration points
This register bank integrates with every DMA queue-manager and channel instance because its range and credit configuration constrains the DMA subsystem globally. It also overlaps conceptually with `dma_nrtr_*`, which governs routing and split behavior closer to the interconnect edges.

## Risks
The arrayed layout creates indexing risk, especially because LBW exposes 16 windows while HBW exposes 8 windows with split high/low words. Incorrect pairing of mask and base indices can create silent routing or protection bugs. `SRAM_BUSY` also hints at sequencing hazards when software reprograms the block while internal SRAM-backed state is active.

## Test/build signals
Build success is simple macro availability and correct inclusion order. Runtime signals are concrete: values can be read back from the programmed window registers, `SRAM_BUSY` exposes internal activity, and RAZWI registers expose invalid-access handling. Problems in this block would likely surface as DMA routing failures rather than local compilation issues.
