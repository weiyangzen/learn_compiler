# Research: sources/linux/drivers/net/ethernet/intel/ice/ice_xsk.c

## Purpose
`ice_xsk.c` implements AF_XDP zero-copy support for the ice driver. It manages XSK pool attachment, queue restart around pool changes, zero-copy Rx buffer allocation, XDP action execution on received packets, XSK Tx descriptor production, wakeup handling, queue-vector IRQ/NAPI helpers, and cleanup of XSK-backed rings.

## Important APIs/Data Structures
Public APIs include `ice_xsk_pool_setup`, `ice_realloc_rx_xdp_bufs`, `ice_alloc_rx_bufs_zc`, `ice_clean_rx_irq_zc`, `ice_xmit_zc`, `ice_xsk_wakeup`, `ice_xsk_any_rx_ring_ena`, `ice_xsk_clean_rx_ring`, `ice_xsk_clean_xdp_ring`, and queue-vector helpers. Core structures are `struct ice_vsi`, `struct ice_rx_ring`, `struct ice_tx_ring`, `struct ice_q_vector`, `struct xsk_buff_pool`, `struct xdp_buff`, and hardware Rx/Tx descriptors.

## Control Flow
Pool setup validates VSI type and queue bounds, disables the queue pair if the interface is up with XDP enabled, reallocates the Rx `xdp_buf` array for XSK or normal buffers, maps/unmaps DMA for the pool, then re-enables the queue pair and schedules NAPI when needed. Rx zero-copy allocation batches XSK buffers into Rx descriptors and bumps the tail. Rx cleaning walks completed descriptors, assembles fragmented XDP buffers, runs the XDP program, handles REDIRECT/TX/DROP/PASS/ABORTED, builds SKBs for PASS, replenishes descriptors, updates stats, and maintains need-wakeup state. Tx zero-copy cleans completed descriptors, peeks AF_XDP Tx descriptors in batches, writes hardware descriptors with DMA sync, updates tail and stats, and sets need-wakeup.

## Dependencies
The file includes BPF/XDP and AF_XDP kernel headers plus `ice.h`, `ice_base.h`, `ice_type.h`, `ice_xsk.h`, `ice_txrx.h`, `ice_txrx_lib.h`, and `ice_lib.h`. It relies on XDP helpers, XSK pool DMA APIs, NAPI, queue pair enable/disable helpers, ice descriptor builders, interrupt programming, and ring statistics helpers.

## Integration Points
The netdev XDP setup path calls `ice_xsk_pool_setup`. NAPI Rx polling can call `ice_clean_rx_irq_zc` for XSK-enabled rings. XDP Tx paths use the XDP ring helpers here. `ndo_xsk_wakeup` is implemented by `ice_xsk_wakeup`. Queue-vector helpers are used when queue pairs are restarted for XSK pool transitions.

## Risks
This code is sensitive to ring wrap, descriptor ownership, DMA sync direction, XDP fragmented buffer handling, and XSK need-wakeup semantics. Queue disable/re-enable failures during pool setup can leave a pool mapped but the queue not restarted. `ice_clean_rx_irq_zc` assumes an XDP program is present for the zero-copy path. Mixed XDP_TX and AF_XDP Tx completion must correctly distinguish `ICE_TX_BUF_XSK_TX` from user Tx frames.

## Test/Build Signals
Build is controlled by `CONFIG_XDP_SOCKETS`. Runtime tests should cover pool bind/unbind on valid and invalid queues, XDP_PASS/TX/REDIRECT/DROP/ABORTED, multi-buffer Rx, Tx batching and ring wrap, need-wakeup mode, interface down/carrier down wakeup errors, queue restart under traffic, and cleanup on device close or XDP disable.
