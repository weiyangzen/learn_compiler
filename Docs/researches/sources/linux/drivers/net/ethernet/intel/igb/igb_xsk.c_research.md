# Research: sources/linux/drivers/net/ethernet/intel/igb/igb_xsk.c

## Purpose
This file implements AF_XDP zero-copy support for the `igb` driver. It attaches and detaches XSK buffer pools to queue pairs, swaps the Rx buffer metadata layout between normal skb and zero-copy modes, fills hardware Rx descriptors from XSK buffers, processes zero-copy Rx through XDP actions, transmits XSK Tx descriptors, and provides the driver wakeup hook used by AF_XDP sockets.

## Important APIs/Data Structures
The public driver-facing functions are `igb_xsk_pool`, `igb_xsk_pool_setup`, `igb_alloc_rx_buffers_zc`, `igb_clean_rx_ring_zc`, `igb_clean_rx_irq_zc`, `igb_xmit_zc`, and `igb_xsk_wakeup`. Important structures are `struct igb_adapter`, `struct igb_ring`, `struct igb_q_vector`, `struct xsk_buff_pool`, `struct xdp_buff`, `struct xdp_desc`, `struct igb_tx_buffer`, and `union e1000_adv_rx_desc`/`union e1000_adv_tx_desc`.

`rx_buffer_info_zc` stores pointers to XSK-owned `xdp_buff` objects, while normal mode uses `rx_buffer_info`. The Tx path marks buffers with `IGB_TYPE_XSK`. Queue state is protected through ring flags such as `IGB_RING_FLAG_TX_DISABLED` and adapter state bits such as `__IGB_DOWN`.

## Control Flow
Pool setup validates queue ids and real queue counts. Enabling maps the XSK pool for DMA, disables a running queue pair if needed, reallocates Rx metadata to zero-copy form, reenables the rings, and kicks NAPI through `igb_xsk_wakeup`. Disabling reverses that sequence: disable rings if live, DMA-unmap the pool, reallocate normal Rx buffer info, then reenable.

Zero-copy Rx allocation uses `igb_fill_rx_descs` to batch allocate XSK buffers, write DMA addresses into descriptors, clear descriptor length fields, wrap around the ring, and update the hardware tail after a write memory barrier. `igb_clean_rx_irq_zc` loops until budget or empty descriptor, syncs XSK DMA for CPU, strips inline PTP timestamp headers when present, runs the XDP program, handles redirect/Tx/drop/abort outcomes, constructs an skb for `XDP_PASS`, updates statistics, replenishes descriptors, and updates need-wakeup hints.

Zero-copy Tx uses `xsk_tx_peek_release_desc_batch` up to available descriptor budget, maps each XSK descriptor to a DMA address, programs advanced Tx descriptors, records byte counts and descriptor watch pointers, updates netdev Tx queue accounting, and writes the ring tail. Wakeup validates device state, queue id, XDP enablement, and pool presence, then raises a software interrupt through MSI-X or legacy interrupt cause registers.

## Dependencies
The file depends on the kernel AF_XDP and XDP APIs from `<net/xdp_sock_drv.h>`, `<net/xdp.h>`, and BPF tracing. It calls core `igb` helpers from other files, including queue configure/clean routines, descriptor utilities, XDP finalization and xmit-back helpers, skb field processing, PTP packet timestamp extraction, and stats updates. Hardware register access and descriptor formats come through `e1000_hw.h` and `igb.h`.

## Integration Points
The netdev AF_XDP setup path calls `igb_xsk_pool_setup`. NAPI Rx processing selects `igb_clean_rx_irq_zc` when a zero-copy pool is attached. Tx polling or wakeups call `igb_xmit_zc` to drain socket Tx descriptors. The XDP program loaded on an Rx ring controls whether received packets are redirected, transmitted back, dropped, or converted to skbs.

## Risks
Pool enable/disable is sensitive to live queue state: DMA mapping, NAPI disable, ring cleanup, metadata reallocation, and reenable must remain ordered. Descriptor ring wrap handling must leave one unused descriptor and update `next_to_use`/`next_to_clean` consistently. Need-wakeup hints can stall sockets if set or cleared incorrectly. `igb_construct_skb_zc` copies packet data out of XSK memory for `XDP_PASS`, so metadata offsets and timestamp header stripping must stay correct. The Tx path currently sets Report Status on every descriptor, which the file itself marks as an optimization opportunity.

## Test/Build Signals
Build coverage requires `CONFIG_XDP_SOCKETS`-compatible kernel AF_XDP APIs and `CONFIG_IGB`. Runtime validation should bind an AF_XDP socket in zero-copy mode, verify pool setup/teardown while the interface is up and down, exercise XDP_PASS/XDP_DROP/XDP_TX/XDP_REDIRECT, check need-wakeup behavior, transmit through the XSK Tx ring, and confirm no DMA mapping leaks or ring stalls under wraparound.
