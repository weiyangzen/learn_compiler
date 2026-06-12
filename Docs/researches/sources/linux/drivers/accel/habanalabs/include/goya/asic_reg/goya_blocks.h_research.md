# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/goya_blocks.h

## Purpose
This header is the top-level Goya block map. It assigns base addresses, maximum offsets, and section sizes to the ASIC’s functional blocks, ranging from compute engines and routers to PLLs, debug monitors, and CoreSight components.

## Important APIs/data structures
The core data structure is repeated triples of macros: `mm<block>_BASE`, `<BLOCK>_MAX_OFFSET`, and `<BLOCK>_SECTION`. Within the subset at hand, notable entries include `MME1_RTR`, `DMA_NRTR`, `DMA_QM_0..4`, `DMA_CH_3`, `DMA_CH_4`, `MC_PLL`, `IC_PLL`, and `DMA_MACRO`, plus many associated debug and performance-monitor sections such as `*_CS_STM_BASE`, `*_CS_CTI_BASE`, `*_BMON_*_BASE`, and funnel blocks.

## Control flow
There is no runtime control flow in the C sense, but the file encodes the address-decoding flow for the whole device. Drivers use these bases to form absolute MMIO addresses, validate register-range assumptions, and understand colocation of related blocks, such as each DMA QMAN sitting next to its DMA channel or the DMA macro owning a large debug perimeter.

## Dependencies
This file is referenced by `goya_regs.h`, which includes it before pulling in the individual register headers. Many reports in this subset rely on it for contextual base/section information that the per-block register files do not repeat.

## Integration points
`goya_blocks.h` is the bridge between local register-offset headers and the global physical layout. It allows code using `dma_qm_*`, `dma_ch_*`, `dma_macro_*`, `dma_nrtr_*`, `mme1_rtr_*`, and PLL headers to reason about full addresses, address windows, and nearby trace/monitor blocks.

## Risks
Because the file is large and repetitive, stale assumptions about section size or base placement are an obvious risk. It is also easy to misuse `SECTION` as a strict block length when some surrounding debug/trace blocks are separate sections. Consumers must treat these constants as hardware ABI, not as inferred structure names.

## Test/build signals
Build signals include successful inclusion by `goya_regs.h` and any code that derives MMIO window sizes from the `*_MAX_OFFSET` values. Runtime signals are indirect: correct block addressing is foundational, so errors here tend to surface as read/write timeouts, impossible register values, or overlapping mapping bugs elsewhere.
