# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_xsk.c

## Purpose
`otx2_xsk.c` implements AF_XDP zero-copy support for OcteonTX2 queues. It maps XSK pools, swaps RX queues into XSK-backed buffers, handles wakeups, attaches XSK pools to XDP send queues, and submits user-space TX descriptors as NIX SQEs.

## Important APIs/Data Structures
Public functions are `otx2_xsk_pool_alloc_buf()`, `otx2_xsk_pool_enable()`, `otx2_xsk_pool_disable()`, `otx2_xsk_pool_setup()`, `otx2_xsk_wakeup()`, `otx2_attach_xsk_buff()`, and `otx2_zc_napi_handler()`. It uses `struct xsk_buff_pool`, `struct xdp_buff`, `struct xdp_desc`, `otx2_pool`, `otx2_snd_queue`, and NIX SQE descriptor structures.

## Control Flow
Enabling maps the XSK pool for DMA, marks the queue in `af_xdp_zc_qidx`, cleans the existing receive queue, reprograms RSS to exclude the queue, and triggers NAPI. Disabling detaches the SQ pool pointer, cleans the queue, clears the bitmap, unmaps DMA, and restores RSS participation. NAPI zero-copy TX peeks a batch of XSK descriptors, converts raw XSK DMA addresses to SQEs, and flushes them to hardware.

## Dependencies
The file depends on Linux XDP socket driver APIs, XDP/BPF headers, the common NIC mailbox and queue helpers, NIX descriptor definitions, and `otx2_txrx.c` helper functions such as `otx2_cleanup_rx_cqes()`, `otx2_read_free_sqe()`, and `otx2_xdp_sqe_add_sg()`.

## Integration Points
`otx2_xsk_pool_setup()` is used by netdev XSK setup paths outside this file. `otx2_xsk_wakeup()` triggers the queue's NAPI context. `otx2_txrx.c` calls `otx2_zc_napi_handler()` on TX completion paths and uses XSK pool fields during XDP RX. RSS changes integrate with the NIC RSS table because XSK-owned queues should not receive normal RSS traffic.

## Risks
RX queue cleanup and context disable must happen while the interface may still have pending CQEs or aura pointers. XSK DMA alignment adjustment modifies `xdp->data`, so unaligned address handling must stay consistent with hardware headroom. Wakeup paths must validate queue IDs and interface state. Pool enable/disable races with NAPI or interface down can cause buffer ownership bugs.

## Test/Build Signals
Build signals require XDP socket driver symbols. Runtime signals include successful `xsk_pool_dma_map()`/unmap, AF_XDP zero-copy bind/unbind, traffic through XSK RX/TX rings, correct need-wakeup behavior, no RSS delivery to XSK queues after enable, and no leaked buffers after disable.
