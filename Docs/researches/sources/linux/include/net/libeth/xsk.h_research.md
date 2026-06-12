# Research: sources/linux/include/net/libeth/xsk.h

## Purpose
This header specializes the libeth XDP helper layer for AF_XDP zero-copy sockets. It implements generic helpers for XSK XDP_TX bulking, XSK userspace Tx descriptor transmission, XSK Rx buffer processing, fill-queue refilling, wakeups, and pool setup while reusing the queue and bulk abstractions from `xdp.h`.

## Important APIs/data structures
- XSK XDP_TX helpers: `libeth_xsk_tx_queue_head`, `libeth_xsk_tx_queue_frag`, `libeth_xsk_tx_queue_bulk`, `libeth_xsk_tx_fill_buf`, and `libeth_xsk_tx_flush_bulk`.
- Tx metadata helpers: `libeth_xsktmo_req_csum`, `__libeth_xsktmo`, `__libeth_xsk_xmit_fill_buf_md`, `__libeth_xsk_xmit_fill_buf`, and `libeth_xsk_xmit_fill_buf`.
- XSK userspace Tx helper: `libeth_xsk_xmit_do_bulk`, which peeks XSK descriptors and transmits them through libeth descriptor callbacks.
- Rx helpers: `libeth_xsk_tx_init_bulk`, `libeth_xsk_buff_add_frag`, `libeth_xsk_process_buff`, `libeth_xsk_buff_stats_frags`, `__libeth_xsk_run_prog`, `libeth_xsk_run_prog`, `__libeth_xsk_run_pass`, `libeth_xsk_run_pass`, and `libeth_xsk_finalize_rx`.
- Wrapper macros: `LIBETH_XSK_DEFINE_FLUSH_TX`, `LIBETH_XSK_DEFINE_RUN_PROG`, `LIBETH_XSK_DEFINE_RUN_PASS`, `LIBETH_XSK_DEFINE_RUN`, and `LIBETH_XSK_DEFINE_FINALIZE`.
- `struct libeth_xskfq` models an XSK fill queue with a hot-path `libeth_xskfq_fp` group, pool, software entries, hardware descriptors, producer index, pending refill counters, buffer sizing, and NUMA node.
- Pool and wakeup APIs are `libeth_xskfq_create`, `libeth_xskfq_destroy`, `libeth_xskfqe_alloc`, `libeth_xsk_init_wakeup`, `libeth_xsk_wakeup`, and `libeth_xsk_setup_pool`.

## Control flow
For XSK XDP_TX on the Rx path, buffers are queued into a libeth bulk, fragments are appended when present, and the driver flush callback moves them to hardware descriptors. For userspace XSK Tx, the caller has already locked and cleaned the queue, `libeth_xsk_xmit_do_bulk` clears need-wakeup if needed, peeks a descriptor batch from the pool, casts pool descriptors to compatible `libeth_xdp_tx_frame` entries, fills DMA/metadata descriptors, invokes the driver xmit callback, finalizes transmission, and restores need-wakeup.

For XSK Rx, descriptors become `libeth_xdp_buff` objects through `libeth_xsk_process_buff`; empty buffers are freed, non-head fragments are attached to a head buffer, and head data is prefetched. The XDP program is run with redirect optimized inline, while other verdicts route through slower handling. PASS buffers become skbs via `xdp_build_skb_from_zc` and a driver populate callback, then enter GRO.

## Dependencies
This header depends directly on `net/libeth/xdp.h` and `net/xdp_sock_drv.h`. It uses XSK buffer-pool APIs such as `xsk_buff_alloc_batch`, `xsk_tx_peek_release_desc_batch`, DMA sync helpers, metadata request APIs, EOP descriptor checks, and need-wakeup management. It also uses NAPI, sk_buff conversion, and libeth Rx statistics.

## Integration points
Drivers provide descriptor preparation, hardware xmit, finalization, metadata preparation, and skb population callbacks. The `LIBETH_XSK_DEFINE_*` macros generate per-driver functions for XSK Rx and XSK XDP_TX. Pool binding enters through `libeth_xsk_setup_pool`, fill-queue lifecycle through `libeth_xskfq_create/destroy`, and ndo_xsk_wakeup through `libeth_xsk_init_wakeup` plus `libeth_xsk_wakeup`.

## Risks
The header relies on structural compatibility between `xdp_desc` arrays and `struct libeth_xdp_tx_frame`. Metadata support is conditional and optimized with compile-time assumptions, so an incompatible metadata ops pointer or unsupported checksum offload contract can produce incorrect descriptors. Fragmented XSK frames require exact FIRST/LAST/MULTI flag handling. Fill-queue refilling updates `ntu` but leaves `pending` recalculation to callers, which can desynchronize refill logic if omitted.

## Test/build signals
Build signals include the `XDP_TXMD_FLAGS_VALID` assertion, successful compilation with and without XDP socket metadata support, and driver macro expansion. Runtime coverage should include zero-length Rx descriptors, fragmented Rx and Tx frames, XDP_REDIRECT fast path, XDP_PASS skb construction failure, checksum metadata requests, need-wakeup toggling, budget exhaustion in `libeth_xsk_xmit_do_bulk`, fill-queue wraparound, pool enable/disable, and cross-queue wakeups.
