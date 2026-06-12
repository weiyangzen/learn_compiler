# Research: sources/linux/drivers/net/ethernet/sunplus/spl2sw_desc.c

## Purpose
This file allocates, initializes, flushes, cleans, and frees the Sunplus MAC TX/RX descriptor rings and their associated SKB/DMA bookkeeping.

## Important APIs/Data Structures
Public functions include `spl2sw_descs_init()`, `spl2sw_descs_alloc()`, `spl2sw_rx_descs_init()`, `spl2sw_tx_descs_init()`, `spl2sw_descs_clean()`, and `spl2sw_descs_free()`. It operates on `struct spl2sw_common`, `struct spl2sw_mac_desc`, and `struct spl2sw_skb_info`. The descriptor memory is one coherent DMA allocation split into a TX ring plus guard descriptors followed by two RX rings.

## Control Flow
`spl2sw_descs_init()` seeds ring sizes and cursor state, allocates the coherent descriptor block, clears TX descriptors, then allocates RX SKBs and maps them for DMA. RX descriptors are populated with `addr1`, buffer length in `cmd2`, end-of-ring bit on the last descriptor, and finally `RXD_OWN` after a write barrier. Clean/free paths clear ownership, unmap DMA mappings, free SKBs, release RX info arrays, and finally free the coherent descriptor area.

## Dependencies
It depends on DMA mapping APIs, SKB allocation/free APIs, coherent memory allocation, `kzalloc_objs()`, and the descriptor constants from `spl2sw_define.h`.

## Integration Points
Probe calls `spl2sw_descs_init()` before MAC initialization. MAC reset calls `spl2sw_rx_descs_flush()`. Remove and error paths call `spl2sw_descs_free()`. TX/RX NAPI paths assume the mapping and cursor state prepared here.

## Risks
Error unwinding after a failed RX DMA map does not explicitly free the just-allocated SKB before `mapping` is recorded, so this path deserves scrutiny. Memory barriers are critical because ownership bits are shared with hardware. The coherent allocation layout must remain synchronized with hardware base-address programming in `spl2sw_mac.c`.

## Test/Build Signals
Compile with DMA API checks enabled if possible. Runtime signals include successful probe, absence of DMA mapping warnings, clean module removal, RX refill after traffic, and no leaks under repeated interface up/down cycles.
