# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_2_regs.h

## Purpose
This auto-generated header defines the MMIO offsets for Goya DMA channel 2. Like channel 1, it is a replicated instance of the common `DMA_CH` prototype with its own base address region.

## Important APIs/Data Structures
- The register inventory matches the other DMA channels: configuration, error/completion reporting, linear DMA programming, launch and status registers, rate limiting, tensor DMA geometry for five source and five destination dimensions, and `MEM_INIT_BUSY`.
- Its address block starts at `0x411000`, which separates channel 2 from the lower channel instances while preserving layout identity.

## Control Flow
Consumer code can follow the same operational sequence used for channels 0 and 1: write configuration, fill address and geometry registers, commit the transfer, and poll status/busy state. The identical ordering is useful for table-driven or macro-generated DMA programming code.

## Dependencies
This header is offsets only. It relies on external field definitions for the `DMA_CH` prototype and on shared driver logic that knows how to interpret the repeated register pattern. Within the provided set, channel-0 masks are the semantic reference point.

## Integration Points
- Generic multi-channel DMA abstractions.
- Per-channel workload distribution or striping logic.
- Error-dump and diagnostics code that needs to inspect channel 2 state specifically.

## Risks
- Replicated register maps can hide channel-selection bugs because the programming sequence still "looks right" while touching the wrong engine.
- Tensor DMA sections are large and repetitive, so dimension-index mistakes are easy when generating register offsets programmatically.
- Any divergence between hardware instances would be difficult to detect from this header alone because the layout is purely structural.

## Test/Build Signals
Confidence signals include successful use of generic DMA code against channel 2, correct isolation of channel-2 activity from other channels, and parity of linear/tensor DMA behavior across all three documented channel register maps.
