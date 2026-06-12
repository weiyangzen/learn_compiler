# Research: sources/linux/drivers/net/wireless/marvell/mwifiex/util.h

## Purpose
`util.h` defines shared helper types and inline accessors for mwifiex utility code. Its main job is to standardize how mwifiex stores DMA mapping metadata and RX/TX metadata inside `skb->cb`, and to provide debug-table macros and a small unaligned little-endian helper.

## Important APIs/Data Structures
Important structures are `mwifiex_dma_mapping`, `mwifiex_cb`, and `mwifiex_debug_data`. Inline APIs are `MWIFIEX_SKB_RXCB`, `MWIFIEX_SKB_TXCB`, `mwifiex_store_mapping`, `mwifiex_get_mapping`, `MWIFIEX_SKB_DMA_ADDR`, and `le16_unaligned_add_cpu`. It also declares `mwifiex_debug_info_to_buffer`.

## Control Flow
The inline accessors cast `skb->cb` to `struct mwifiex_cb`. RX and TX helpers return the union members used by receive and transmit paths. Mapping helpers copy DMA address/length into or out of the shared control block. `MWIFIEX_SKB_DMA_ADDR` fetches only the stored DMA address. `le16_unaligned_add_cpu` reads an unaligned little-endian value, adds a CPU-endian `u16`, and writes it back unaligned.

## Dependencies
This header depends on kernel `sk_buff`, DMA address types, endian helpers, `offsetof`, `sizeof_field`, and core mwifiex metadata types `mwifiex_rxinfo`, `mwifiex_txinfo`, `mwifiex_debug_info`, and `mwifiex_adapter` from surrounding headers.

## Integration Points
Station/uAP TX and RX, generic TX/RX, USB/PCIe/SDIO DMA paths, and utility debug formatting all use these helpers to avoid ad hoc `skb->cb` casts. The debug macros are used by `util.c` to build the static debug item table.

## Risks
`skb->cb` is a small shared scratch area; any added fields in `mwifiex_cb` must keep `sizeof(struct mwifiex_cb) <= sizeof(skb->cb)`. RX and TX metadata share a union, so callers must not expect both to be valid simultaneously. DMA mapping helpers blindly copy metadata and rely on correct ownership by bus code.

## Test/Build Signals
Build-time `BUILD_BUG_ON` in `MWIFIEX_SKB_RXCB` catches oversized control-block layout. Runtime signals include correct TX/RX metadata propagation, DMA unmap correctness in bus drivers, and debug info formatting compiling against the macro-defined offsets.
