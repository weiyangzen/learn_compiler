# Research: sources/linux/drivers/net/ethernet/netronome/nfp/nfdk/rings.c

## Purpose
This file supplies NFDK-specific ring allocation, reset, debug printing, and the `nfp_dp_ops` instance used by the common NFP netdev code.

## Important APIs and Data Structures
- `nfp_nfdk_ops` is the exported `struct nfp_dp_ops` for NFDK.
- `nfp_nfdk_tx_ring_alloc()`, `nfp_nfdk_tx_ring_free()`, and `nfp_nfdk_tx_ring_reset()` manage TX descriptor memory and software TX buffers.
- `nfp_nfdk_print_tx_descs()` emits descriptor and software-buffer state for debugfs-style inspection.
- Empty `tx_ring_bufs_alloc/free` hooks exist because NFDK allocates software TX buffers with the descriptor ring rather than a separate per-open buffer phase.

## Control Flow
TX ring allocation multiplies the configured packet descriptor count by the simple-packet descriptor count, allocates coherent DMA descriptors and `kvzalloc` software slots, then configures XPS for non-XDP data rings. Reset walks outstanding non-XDP descriptors, unmaps head and fragment DMA mappings, frees SKBs, recognizes closed-block NOP regions, zeroes the ring, clears pointers, and resets the netdev TX queue.

## Dependencies
It depends on `nfp_net.h` ring structures, `nfp_net_dp.h` helper callbacks, `nfdk.h` descriptor constants, DMA coherent allocation, and seq_file for descriptor dumps.

## Integration Points
`nfp_net_alloc()` selects `nfp_nfdk_ops` for NFDK firmware. `nfp_net_common.c` calls the ops during ring prepare/free/reset, NAPI registration, and netdev transmit. Debugfs code can use `print_tx_descs`.

## Risks
Reset must mirror descriptor counting in `dp.c`; mismatches leak DMA mappings or free the wrong SKB. Allocation computes ring count as `txd_cnt * NFDK_TX_DESC_PER_SIMPLE_PKT`, so feature changes that increase minimum descriptors must update the ops fields and accounting together.

## Test and Build Signals
Signals include successful NFDK open/close/reconfigure cycles, MTU/ring-size changes, debug descriptor dumping, XDP ring handling, and clean DMA debug output during reset and module unload.
