# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/dma_ch_3_regs.h

## Purpose
This auto-generated header defines the memory-mapped register offsets for DMA channel 3 in the Goya ASIC. It exposes both linear DMA programming registers and the tensor-DMA register bank used for multidimensional source and destination layouts.

## Important APIs/data structures
The file exports `mmDMA_CH_3_*` preprocessor constants only. Important groups are `CFG0/CFG1/CFG2`, error-message and completion-address registers, `LDMA_*` source/destination/size registers, `COMIT_TRANSFER`, `STS0..STS4`, per-direction rate-limit registers, the `TDMA_CTL` register, five-dimensional `TDMA_SRC_*` and `TDMA_DST_*` ROI/stride/start-offset arrays, and `MEM_INIT_BUSY`.

## Control flow
The implied control sequence is register-programming driven. Software writes configuration and completion-message addresses, populates source/destination addresses plus transfer size, then commits the operation through `mmDMA_CH_3_COMIT_TRANSFER`. For tensor DMA, software first programs base addresses, then each ROI, valid-element count, start offset, and stride lane before arming `TDMA_CTL`. Status registers and `*_STS` address snapshots provide completion/error observation.

## Dependencies
This header is standalone apart from its include guard, but it is aggregated by `goya_regs.h` and positioned in the global address map by `goya_blocks.h`, which defines `mmDMA_CH_3_BASE`, `DMA_CH_3_MAX_OFFSET`, and the related debug/monitor sections.

## Integration points
It integrates with DMA queue-manager programming through the per-engine command processor offsets described in the DMA QM headers, with common enable/stop macros from `goya_masks.h`, and with the shared DMA fabric blocks `dma_macro_*` and `dma_nrtr_*` that govern routing and address-window policy around the channel.

## Risks
The main risk is misuse of raw offsets because there are no typed helpers or field masks in this file. The repeated TDMA register pattern is easy to index incorrectly, especially across five dimensions. The `COMIT_TRANSFER` spelling is hardware-defined, so code must match it exactly rather than “fixing” the name.

## Test/build signals
Build-time success is primarily successful inclusion through `goya_regs.h` and absence of undefined `mmDMA_CH_3_*` references. Runtime-oriented signals exposed here are `STS0..STS4`, the `*_STS` address/size snapshots, and `MEM_INIT_BUSY`, which together are the visible evidence that channel programming, completion reporting, and memory initialization sequencing are behaving as expected.
