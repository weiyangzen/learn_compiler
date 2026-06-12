# Research: sources/linux/drivers/net/ethernet/fungible/funeth/funeth_rx.c

## Purpose
`funeth_rx.c` implements the Fungible receive data path. It manages Rx page allocation and reuse, CQE parsing, packet gathering across buffers, optional XDP execution, skb construction, GRO delivery, Rx NAPI polling, and two-stage Rx queue allocation/free.

## Important APIs/Data Structures
- Public queue APIs are `fun_rxq_napi_poll()`, `fun_rxq_set_bpf()`, `funeth_rxq_create()`, `fun_rxq_create_dev()`, and `funeth_rxq_free()`.
- Buffer helpers include `funeth_alloc_page()`, `funeth_free_page()`, `cache_offer()`, `cache_get()`, `get_buf()`, and `fun_gather_pkt()`.
- Packet processing is centered on `fun_handle_cqe_pkt()`, with `fun_process_cqes()` walking fresh CQEs.
- XDP handling is in `fun_run_xdp()`, using `XDP_PASS`, `XDP_TX`, `XDP_REDIRECT`, `XDP_DROP`, and exception paths.
- Queue allocation uses `fun_rxq_create_sw()` for host memory and `fun_rxq_create_dev()` for hardware SQ/CQ resources.

## Control Flow
The Rx NAPI poller calls `fun_process_cqes()`, which resolves the per-CPU XDP TX queue if present, then loops while CQ phase tags indicate new completions. Each CQE is advanced, fragments are gathered from the receive buffer ring, an XDP program may consume or mutate the packet, and an skb is built either with `napi_build_skb()` for single-buffer packets with headroom or `napi_get_frags()` for fragmented packets. Hash, checksum, RX queue index, and optional hardware timestamp metadata are attached before GRO delivery. At poll end, pending XDP TX/redirect flushes run, Rx buffer doorbells are posted when enough buffers have been consumed, and the CQ doorbell re-arms interrupts if NAPI completed.

Buffer ownership uses a page-cache scheme: pages are given many driver-held refs to avoid frequent refcount writes, reusable pages are DMA-synced and recycled, and unsuitable pages are unmapped and drained. `fun_gather_pkt()` returns whether the driver can safely grant page references to the stack; if not, packet processing falls into the memory-drop path. Queue setup first allocates host RQ/CQ memory, buffer state, cache, and initial pages; device setup registers XDP RXQ info, creates the hardware RQ and CQ, assigns the IRQ, posts initial buffers, and stores headroom based on XDP state.

## Dependencies
- Kernel DMA mapping, page refcount, SKB/GRO, NAPI, XDP, BPF, IRQ, and PCI APIs.
- Fungible queue/admin helpers from `fun_queue.h` and private state from `funeth.h`.
- Shared queue structures and constants from `funeth_txrx.h`.
- Tracepoints from `funeth_trace.h`; this file defines `CREATE_TRACE_POINTS`.
- XDP TX handoff to `fun_xdp_tx()` and doorbell helper from `funeth_tx.c`/`funeth_txrx.h`.

## Integration Points
- `funeth_main.c` creates, destroys, and reconfigures Rx queues through the exported queue APIs.
- `fun_rxq_set_bpf()` is called by XDP setup/teardown to change queue headroom and program pointers.
- EtHTool and netdev stats consume `funeth_rxq_stats`.
- Hardware timestamp settings from `funeth_main.c` affect whether CQE timestamps are copied into skb hwtstamps.

## Risks
- Page reuse depends on accurate `pg_refs` accounting; leaks or underflows can corrupt receive ownership.
- XDP TX/redirect only proceeds when the driver can give up the buffer reference; otherwise packets pass to skb path, which may surprise XDP behavior expectations.
- CQ phase handling and DMA barriers must remain correct to avoid reading stale descriptors.
- Multi-fragment receive is capped by `RX_MAX_FRAGS`; device MTU and buffer layout assumptions must stay aligned.
- `q->stats.rx_bufs = q->rq_mask` during SW queue creation appears one less than the full ring depth, which may be intentional accounting but is worth reviewing if buffer stats are audited.
- Error unwinding must unregister XDP RXQ info and destroy hardware SQ/CQ in the correct order.

## Test/Build Signals
- Build with XDP enabled should confirm tracepoint generation and XDP APIs compile.
- Runtime tests should cover small packets, jumbo/multi-fragment packets, checksum/hash metadata, GRO merge paths, timestamp-on/off, and memory pressure.
- XDP tests should cover PASS, TX, REDIRECT, DROP, invalid action, and detach/attach headroom changes.
- Queue open/close and ring replacement tests should check for DMA mapping leaks and page refcount warnings.
