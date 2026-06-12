# Research: sources/linux/net/sunrpc/xprtrdma/svc_rdma_recvfrom.c

## Purpose

`svc_rdma_recvfrom.c` implements the server-side receive path. It allocates and posts Receive buffers, handles Receive completions, parses RPC/RDMA headers, builds `svc_rqst.rq_arg`, detects backchannel replies, and coordinates two-stage request assembly when incoming Read chunks must be fetched by RDMA Read.

## Important APIs and Data Structures

- `svc_rdma_recv_ctxt_alloc()`, `svc_rdma_recv_ctxt_get()`, `svc_rdma_recv_ctxt_put()`, and `svc_rdma_recv_ctxts_destroy()` manage receive contexts.
- `svc_rdma_post_recvs()` preallocates receive contexts and posts the initial Receive WRs.
- `svc_rdma_wc_receive()` handles Receive completions and queues completed contexts on `sc_rq_dto_q`.
- `svc_rdma_flush_recv_queues()` drains queued receive and read-complete contexts during teardown.
- `svc_rdma_xdr_decode_req()` parses the fixed RPC/RDMA header and chunk lists.
- `svc_rdma_recvfrom()` is the `svc_xprt_ops.xpo_recvfrom` implementation.
- Key state lives in `struct svc_rdma_recv_ctxt`, especially `rc_recv_buf`, parsed chunk lists, `rc_cc`, saved XDR argument state, pages under I/O, and `rc_inv_rkey`.

## Control Flow

Receive setup allocates enough contexts for posted Receives and in-process requests, maps each context's inline receive buffer for DMA, and posts WRs in batches. On a successful Receive completion, the completion handler refreshes the Receive Queue if needed, records byte length, queues the context on `sc_rq_dto_q`, sets `XPT_DATA`, and enqueues the service transport unless connection establishment is still pending.

`svc_rdma_recvfrom()` first checks `sc_read_complete_q` for contexts whose RDMA Reads have finished. Those contexts are reassembled into an RPC Call immediately. Otherwise it takes the next completed Receive, syncs the DMA buffer for CPU access, constructs a basic `xdr_buf`, and calls `svc_rdma_xdr_decode_req()`. Header decode validates version, message type, Read list, Write list, and Reply chunk; it also populates parsed chunk lists.

If the message is a reverse-direction Reply, it is handed to the backchannel path and dropped from normal server processing. If Read or Position Zero Read chunks are present, the partially built XDR state is saved and `svc_rdma_process_read_list()` posts RDMA Reads, returning zero until those Reads complete. A later call receives the context from `sc_read_complete_q`, transfers sink pages into the current `svc_rqst`, and finishes one of the single-read, multi-read, or PZRC assembly paths. If no Read chunks are needed, the receive context is attached to `rq_xprt_ctxt` and the call length is returned.

## Dependencies

This file depends on RDMA verbs posting/completion APIs, SUNRPC server request/page management, XDR stream helpers, parsed chunk list builders in `svc_rdma_pcl.c`, RDMA Read processing in `svc_rdma_rw.c`, error reply sending in `svc_rdma_sendto.c`, and backchannel reply handling in `svc_rdma_backchannel.c`.

## Integration Points

`svc_rdma_transport.c` registers `svc_rdma_recvfrom()` and calls `svc_rdma_post_recvs()` during accept. `svc_rdma_rw.c` posts RDMA Reads and queues completed receive contexts back to this file's read-complete queue. `svc_rdma_sendto.c` later consumes the receive context attached to `rq_xprt_ctxt` for reply chunk encoding and remote invalidation decisions. Generic SUNRPC server code calls `svc_rdma_release_ctxt()` when request processing is done.

## Risks

- Receive context and page ownership crosses two `svc_rqst` instances when Read chunks are involved, so page transfer and `rc_page_count` clearing must be exact.
- Header sanity checks are the primary guard before parsed chunk allocation; malformed lists can otherwise drive allocation or out-of-bounds decode behavior.
- `svc_rdma_get_inv_rkey()` only selects a remote invalidation key when all chunks share one distinct R_key.
- Receive refresh failure intentionally drops the successful Receive and closes the connection to avoid replay risk.
- Backchannel detection relies on the convention that reverse-direction traffic uses `rdma_msg` with empty chunk lists.

## Test and Build Signals

Runtime coverage should include inline Calls, Calls with one Read chunk, Calls with multiple Read chunks, Position Zero Read chunks, malformed header/version/list cases that generate `RDMA_ERROR`, Receive Queue exhaustion, connection close during pending Reads, and backchannel Reply handling. Tracepoints such as decode errors, post receive, WC receive, read finished, and receive counters are the main diagnostics.
