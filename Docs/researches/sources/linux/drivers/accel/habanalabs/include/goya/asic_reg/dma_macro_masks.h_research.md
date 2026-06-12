# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_macro_masks.h

## Purpose
This header defines bit shifts and masks for the DMA macro block, which appears to sit above individual DMA channels and control address-window filtering, credit limits, and RAZWI fault-routing metadata for both low-bandwidth and high-bandwidth paths.

## Important APIs/data structures
The exported interface is a set of `DMA_MACRO_*_SHIFT` and `DMA_MACRO_*_MASK` macros. Key fields cover LBW hit-block selection, LBW range mask/base programming, HBW range mask/base split across high and low address words, global read/write enable and credit registers, and RAZWI valid/id fields for LBW/HBW write and read transactions.

## Control flow
The masks imply a configuration-first control flow. Software composes values for range-hit routing, address masks, base addresses, and read/write credits using these macros, then writes them into the register offsets from `dma_macro_regs.h`. RAZWI fields suggest a fault or protection path where software or firmware can examine or seed transaction identifiers associated with invalid accesses.

## Dependencies
These masks depend directly on the register bank from `dma_macro_regs.h` and are pulled into the broader platform aggregation through `goya_regs.h`. `goya_masks.h` does not currently wrap these fields into higher-level convenience macros, so downstream code likely uses the raw mask definitions directly.

## Integration points
The file integrates with DMA channels and queue managers indirectly by shaping which address ranges and credits the DMA subsystem can use. It also aligns with `goya_blocks.h`, where the DMA macro block has its own main section plus a large debug/monitor perimeter.

## Risks
The largest risk is misprogramming the split 50-bit HBW address fields because the high and low portions are separated across distinct macros. The file offers no semantic grouping beyond names, so consumers must ensure they write matching base and mask pairs and keep credit values within the declared field widths.

## Test/build signals
Build signals are successful inclusion and correct use of the mask names alongside `mmDMA_MACRO_*` registers. Runtime signals are indirect: properly composed values should be reflected in DMA macro registers and affect address-hit behavior, bandwidth gating, and RAZWI reporting. There are no helper assertions or typed wrappers in this header.
