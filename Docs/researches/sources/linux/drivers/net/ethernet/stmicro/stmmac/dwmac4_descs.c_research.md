# Research: sources/linux/drivers/net/ethernet/stmicro/stmmac/dwmac4_descs.c

## Purpose
This file implements descriptor operations for DWMAC4-style normal, extended, and enhanced DMA descriptors. It interprets TX/RX write-back status, prepares TX/TSO/context descriptors, initializes RX ownership, handles timestamp availability, VLAN insertion/extraction, source address control, split-header support, TBS launch times, address assignment, ring display, and descriptor cleanup.

## Important APIs/Data Structures
`dwmac4_desc_ops` is the exported `struct stmmac_desc_ops` table. `dwmac4_ring_mode_ops` supplies ring-mode buffer sizing. The code operates on `struct dma_desc`, `struct dma_extended_desc`, and `struct dma_edesc`, using descriptor bit definitions from `dwmac4_descs.h` and common status return values such as `tx_done`, `tx_err`, `good_frame`, `discard_frame`, and `dma_own`.

## Control Flow
RX/TX status paths first check DMA ownership and descriptor type/segment state, then update `stmmac_extra_stats` for errors, checksum status, PTP message types, filter matches, and VLAN/timestamp validity. TX preparation sets buffer sizes, packet length, first/last flags, checksum insertion, TSO fields, and finally OWN with a memory barrier for first descriptors. RX timestamp status polls the following context descriptor up to ten times. Context helpers program MSS, VLAN tags, and TBS launch-time fields.

## Dependencies
The file depends on `<linux/stmmac.h>`, local `common.h`, `dwmac4.h`, and `dwmac4_descs.h`. It assumes the stmmac TX/RX ring management code supplies descriptors in the expected ring/enhanced layouts and enforces DMA mapping rules.

## Integration Points
The stmmac core calls these callbacks during TX enqueue, TX completion, RX polling, timestamp extraction, VLAN insertion, TSO setup, descriptor recycling, and debug ring dumps. `dwmac4_dma.c` and `dwmac4_core.c` configure the engine that consumes these descriptors.

## Risks
Descriptor ownership ordering is critical; moving the `dma_wmb()` or OWN writes can race DMA. RX timestamps rely on the next descriptor being a valid context descriptor and can report unavailable after bounded polling. Status decoding updates many stats from little-endian fields; bit definition errors directly affect packet acceptance and offload reporting.

## Test/Build Signals
Build signal is successful DWMAC4 descriptor ops compilation. Runtime signals include clean TX completions, correct error counters under injected descriptor errors, RX checksum and PTP message accounting, VLAN tag insertion/extraction, TSO segmentation, timestamp delivery, TBS scheduling, and readable ring dumps for normal/extended/enhanced descriptor sizes.
