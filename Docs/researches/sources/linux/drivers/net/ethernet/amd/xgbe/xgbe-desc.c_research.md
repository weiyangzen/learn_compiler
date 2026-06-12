# Research: sources/linux/drivers/net/ethernet/amd/xgbe/xgbe-desc.c

## Purpose

This file owns descriptor ring resource allocation and DMA mapping for the AMD XGBE driver. It allocates coherent descriptor rings and per-descriptor metadata, prepares RX page-backed buffers, maps TX skbs into DMA segments, unmaps/free resources, and publishes these operations through the descriptor interface table.

## Important APIs/Data Structures

- `xgbe_init_function_ptrs_desc()` fills `struct xgbe_desc_if` with ring allocation, free, map, unmap, and descriptor-initialization wrapper callbacks.
- `struct xgbe_ring` holds coherent descriptor memory, per-descriptor `struct xgbe_ring_data`, RX page allocators, indices, and cached TX packet state.
- `struct xgbe_ring_data` ties one hardware descriptor to DMA addresses, skb ownership, RX header/buffer page metadata, saved RX state, and TX accounting.
- `struct xgbe_page_alloc` and `struct xgbe_buffer_data` track reusable page allocations, DMA base/offset/length, and which descriptor is responsible for unmapping a page allocation.
- `xgbe_map_tx_skb()` is the TX mapping entry point; `xgbe_map_rx_buffer()` is the RX refill mapping entry point; `xgbe_unmap_rdata()` is the common cleanup path.

## Control Flow

- Ring allocation starts in `xgbe_alloc_ring_resources()`, which walks all channels and initializes TX and RX rings with `xgbe_init_ring()`.
- `xgbe_init_ring()` allocates coherent hardware descriptors on the ring's NUMA node when possible, then allocates zeroed per-descriptor metadata.
- RX descriptor wrapper initialization walks each RX descriptor, stores descriptor virtual/DMA pointers in `rdata`, maps header and payload buffers, clears indices, and calls `hw_if->rx_desc_init()`.
- TX wrapper initialization similarly binds descriptor pointers, resets indices and TX cache state, and calls `hw_if->tx_desc_init()`.
- RX buffer mapping allocates a small header page and a larger payload page if needed, then slices page allocations into descriptor buffers. With RX checksum offload, the header buffer uses `XGBE_SKB_ALLOC_SIZE`; otherwise it uses the full RX buffer size.
- TX skb mapping reserves a context descriptor when TSO MSS or VLAN tag changes, maps the TSO header separately when needed, splits skb linear data and fragments into `XGBE_TX_MAX_BUF_SIZE` chunks, records the skb on the last mapped descriptor, and reports the descriptor count.
- On mapping error or ring teardown, `xgbe_unmap_rdata()` unmaps DMA, frees skb ownership, releases RX page references, unmaps page allocations owned by the descriptor, clears packet state, and drops saved partial-RX state.

## Dependencies

- DMA APIs include `dma_alloc_coherent`, `dma_free_coherent`, `dma_map_page`, `dma_unmap_page`, `dma_map_single`, `dma_unmap_single`, `skb_frag_dma_map`, and mapping-error checks.
- Memory allocation uses `kzalloc_node`, fallback `kzalloc`, `alloc_pages_node`, and page reference helpers.
- Ring traversal depends on macros and types from `xgbe.h`, especially `XGBE_GET_DESC_DATA`, ring counts, and descriptor structures.
- Descriptor field programming is delegated to hardware callbacks from `xgbe-dev.c`; this file prepares memory ownership and mapping state but does not set most descriptor bits.

## Integration Points

- `xgbe-drv.c` calls descriptor interface methods during open/start, stop, RX refill, TX transmit, cleanup, and restart.
- `xgbe-dev.c` consumes the prepared descriptor metadata to program descriptor addresses, lengths, ownership bits, and DMA tail pointers.
- The RX NAPI path relies on `map_rx_buffer()` and `unmap_rdata()` to recycle pages after packets are handed to GRO.
- The TX xmit path relies on `map_tx_skb()` before calling hardware `dev_xmit()`; TX cleanup later uses `unmap_rdata()` to free DMA mappings and skb ownership.

## Risks

- TX mapping must keep descriptor counting consistent with `xgbe_packet_info()` in the transmit path. Any mismatch can overrun available descriptors or leave stale entries.
- RX page slicing relies on page reference and `pa_unmap` ownership rules. Mistakes can leak pages, double-unmap DMA, or reuse a page still owned by an skb fragment.
- Allocation is NUMA-aware but falls back silently; performance can vary if local node allocations fail.
- `xgbe_wrapper_rx_descriptor_init()` breaks out of the per-ring loop on RX mapping failure but still calls `hw_if->rx_desc_init()`, so callers must treat allocation failures before initialization as the stronger guard.
- DMA mapping failures in TX unwind only descriptors between start and current index; correctness depends on every mapped segment having populated `rdata` state before a possible failure.

## Test/Build Signals

- Build signal: `struct xgbe_desc_if` assignments in `xgbe_init_function_ptrs_desc()` must match the interface declared in `xgbe.h`.
- Open/start signal: descriptor allocation and wrapper initialization must succeed before DMA channels are enabled.
- TX signal: TSO, VLAN, fragmented skb, and VXLAN traffic should map into the expected descriptor counts and cleanly reclaim DMA mappings.
- RX signal: sustained receive traffic should refill descriptors without page leaks, DMA mapping errors, or RX buffer unavailable storms.
- Restart/close signal: repeated open/close and restart cycles should leave no leaked coherent memory, skb ownership, or page references.
