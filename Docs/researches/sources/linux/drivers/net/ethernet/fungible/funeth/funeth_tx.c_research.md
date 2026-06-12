# Research: sources/linux/drivers/net/ethernet/fungible/funeth/funeth_tx.c

## Purpose
`funeth_tx.c` implements the Fungible transmit data path. It maps skb and XDP frame memory for DMA, writes hardware Tx descriptors and gather lists, programs checksum/TSO/USO/tunnel/TLS offload metadata, manages queue stopping/restarting, reclaims completed descriptors from NAPI, and allocates/frees Tx and XDP Tx queues.

## Important APIs/Data Structures
- Public entry points are `fun_start_xmit()`, `fun_txq_napi_poll()`, `fun_xdp_tx()`, `fun_xdp_xmit_frames()`, `funeth_txq_create()`, `fun_txq_create_dev()`, and `funeth_txq_free()`.
- Descriptor helpers include `fun_map_pkt()`, `fun_write_gl()`, `write_pkt_desc()`, `fun_unmap_pkt()`, `tx_req_ndesc()`, and `txq_hw_head()`.
- Queue flow-control helpers include `fun_txq_avail()`, `fun_tx_check_stop()`, and `fun_txq_may_restart()`.
- kTLS integration is handled by `fun_tls_tx()` and TLS descriptor emission in `write_pkt_desc()`.
- XDP-specific helpers are `fun_xdpq_clean()`, `fun_xdp_tx()`, `fun_xdp_xmit_frames()`, and `fun_xdpq_purge()`.

## Control Flow
The skb transmit path optionally handles TLS sequencing/fallback, writes descriptors with DMA-mapped skb head/frags, updates producer count, stops the netdev queue if worst-case descriptor space is unavailable, timestamps the skb, and rings the SQ doorbell unless `xmit_more` allows batching. Descriptor writing chooses offload flags based on encapsulated TSO, normal TCP TSO, UDP LSO, checksum partial, IPv4/IPv6, and tunnel checksum requirements. If TLS offload is active and in sequence, a TLS trailer is appended to the descriptor and the socket context's `next_seq` is advanced.

Completion processing reads the hardware head writeback, uses barriers before descriptor state reads, unmaps DMA segments, frees skbs or XDP frames, advances `cons_cnt`, completes netdev TX accounting, and wakes stopped queues once enough descriptors are available. XDP transmit maps a frame, writes a simple packet descriptor, updates stats, and relies on explicit flush or low-space cleanup. Queue setup has SW allocation for ring memory and state, then device allocation through `fun_sq_create()` and `fun_create_and_bind_tx()`.

## Dependencies
- Kernel DMA, skb, TCP/IP/UDP, PCI, netdev queue, XDP, and TLS APIs.
- Fungible descriptor formats and admin helpers from `funeth.h`, `fun_queue.h`, `funeth_ktls.h`, `funeth_txrx.h`, and `funeth_trace.h`.
- Queue lifecycle and IRQ allocation are orchestrated by `funeth_main.c`.

## Integration Points
- `fun_start_xmit()` is registered as `ndo_start_xmit` in `funeth_main.c`.
- `fun_txq_napi_poll()` is registered on TX IRQ NAPI objects.
- `fun_xdp_xmit_frames()` is registered as `ndo_xdp_xmit`.
- Rx XDP `XDP_TX` calls `fun_xdp_tx()` directly and flushes with `fun_txq_wr_db()`.
- EtHTool and netdev stats read counters updated in this file.

## Risks
- Descriptor ring wrap handling in `fun_write_gl()` and `fun_unmap_pkt()` must stay symmetric; mismatch can leak DMA mappings or corrupt descriptors.
- Queue stop/restart relies on barriers pairing between enqueue and reclaim.
- TLS sequence handling must be exact; wrong `next_seq` transitions can offload wrong records or force excess fallback.
- `fun_map_pkt()` unwind must unmap exactly the segments that succeeded.
- XDP queue selection by `smp_processor_id()` requires the allocated XDP queue count to cover online CPUs.
- Device resource creation must destroy the SQ if ETH flow binding fails.

## Test/Build Signals
- Build should cover configs with and without `CONFIG_TLS_DEVICE`.
- Traffic tests should cover checksum offload, IPv4/IPv6 TSO, encapsulated TSO, UDP GSO, non-GSO checksum, fragmented skbs, and `xmit_more` batching.
- kTLS tests should cover in-sequence offload, resync fallback, and drop accounting.
- XDP tests should cover XDP_TX, ndo_xdp_xmit flush, queue-full behavior, and cleanup.
- DMA debug and stress close/open tests should catch mapping leaks and purge bugs.
