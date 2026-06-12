# Research: sources/linux/include/net/libeth/xdp.h

## Purpose
This header is the generic libeth XDP transmit and receive helper layer for Ethernet drivers. It provides stack-allocated buffer and bulk abstractions, queue-sharing locks, timer helpers, XDP_TX and ndo_xdp_xmit paths, XDP program dispatch helpers, metadata helpers, completion cleanup, and feature wiring used by drivers that opt into libeth.

## Important APIs/data structures
- `struct libeth_xdp_buff` extends `struct xdp_buff` with a descriptor pointer and aligned driver-private scratch space while preserving layout compatibility with `xdp_buff` and `xdp_buff_xsk`.
- `LIBETH_XDP_ONSTACK_BUFF` and `LIBETH_XDP_ONSTACK_BULK` create uninitialized hot-path stack objects with compile-time size/alignment checks.
- XDPSQ helpers include `libeth_xdpsq_num`, `libeth_xdpsq_id`, `libeth_xdpsq_get/put`, `libeth_xdpsq_lock/unlock`, and timer helpers around `struct libeth_xdpsq_lock` and `struct libeth_xdpsq_timer`.
- Tx data structures are `struct libeth_xdp_tx_frame`, `struct libeth_xdp_tx_bulk`, `struct libeth_xdpsq`, and `struct libeth_xdp_tx_desc`.
- Core transmit helpers include `libeth_xdp_tx_xmit_bulk`, `libeth_xdp_tx_queue_bulk`, `libeth_xdp_tx_fill_buf`, `__libeth_xdp_tx_flush_bulk`, `libeth_xdp_xmit_queue_bulk`, `libeth_xdp_xmit_fill_buf`, `libeth_xdp_xmit_return_bulk`, and `__libeth_xdp_xmit_flush_bulk`.
- Receive-side helpers include `libeth_xdp_prepare_buff`, `libeth_xdp_process_buff`, `libeth_xdp_buff_add_frag`, `libeth_xdp_run_prog`, `libeth_xdp_run_pass`, `libeth_xdp_finalize_rx`, and the `LIBETH_XDP_DEFINE_*` macro family.
- Metadata and completion helpers include `libeth_xdpmo_rx_hash`, `libeth_xdp_complete_tx`, `libeth_xdp_queue_threshold`, `__libeth_xdp_set_features`, and `libeth_xdp_set_redirect`.

## Control flow
Driver code prepares an on-stack bulk and queue abstraction, queues frames into `struct libeth_xdp_tx_frame` entries, and flushes them through `libeth_xdp_tx_xmit_bulk`. That function calls a driver `prep` callback to lock/clean/build a `struct libeth_xdpsq`, limits the frame count to free descriptors, writes descriptors via `fill` and driver `xmit` callbacks, updates producer and pending counters, and releases the XDPSQ lock.

For Rx, a driver prepares `struct libeth_xdp_buff` from a page-pool buffer, optionally attaches fragments, runs the BPF XDP program, handles common redirect/TX/pass/drop outcomes, converts PASS buffers to skbs through a driver `populate` callback, and finalizes by flushing XDP_TX bulk state and XDP redirects. For ndo_xdp_xmit, xdp_frames are DMA-mapped, optionally including fragments, flushed through the same bulk machinery, and unmapped/freed by completion or exception paths.

## Dependencies
The header depends on BPF/XDP core APIs, page-pool DMA helpers, `skb_shared_info`, NAPI/GRO, static keys, workqueues, tracepoints, and libeth queue element definitions from `net/libeth/rx.h` and `net/libeth/tx.h`. It also relies on `net/xsk_buff_pool.h` for layout compatibility and XSK cleanup declarations.

## Integration points
Drivers integrate by providing queue-specific `prep`, descriptor `xmit`, skb `populate`, completion poll, and finalization callbacks, then instantiate wrappers with `LIBETH_XDP_DEFINE_START`, `LIBETH_XDP_DEFINE_FLUSH_TX`, `LIBETH_XDP_DEFINE_FLUSH_XMIT`, `LIBETH_XDP_DEFINE_RUN`, `LIBETH_XDP_DEFINE_FINALIZE`, and `LIBETH_XDP_DEFINE_END`. Netdevice feature setup flows through `__libeth_xdp_set_features` and redirect enablement through `libeth_xdp_set_redirect`.

## Risks
The code relies on strict layout assumptions, stack object sizing, and pointer-compatible casting between libeth, XDP, and XSK buffer forms. DMA mapping/unmapping, fragment accounting, and bulk exception handling must remain paired or the driver can leak mappings, double-free XDP memory, or report incorrect completion stats. Queue sharing uses a static key and per-queue flag, so incorrect `share` tracking can create unsynchronized multi-CPU Tx access or unnecessary lock overhead. Many helpers are macros and forced-inline callbacks, which makes type mismatches and callback contract violations compile-time or runtime hazards.

## Test/build signals
Build signals include `static_assert` layout checks, endian-specific `__libeth_xdp_tx_len` compilation, and successful compilation of driver `LIBETH_XDP_DEFINE_*` expansions. Runtime signals should cover XDP_PASS, XDP_TX, XDP_DROP, XDP_ABORTED, and XDP_REDIRECT, fragmented XDP frames, ndo_xdp_xmit partial-send exceptions, DMA mapping failure paths, shared XDPSQ locking, cleanup timer requeueing, and `trace_xdp_bulk_tx` drop/sent accounting.
