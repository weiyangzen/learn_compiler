# Research: sources/linux/net/sunrpc/xprtrdma/svc_rdma_sendto.c

## Purpose

`svc_rdma_sendto.c` implements the server-side reply transmit path. It allocates Send contexts, manages Send Queue reservations, encodes RPC/RDMA Reply headers, maps or linearizes inline reply content, chains RDMA Write WRs, posts the final Send WR, sends RPC/RDMA error replies, and releases pages after asynchronous completion.

## Important APIs and Data Structures

- `svc_rdma_send_ctxt_get()`, `svc_rdma_send_ctxt_put()`, and `svc_rdma_send_ctxts_destroy()` manage reusable `svc_rdma_send_ctxt` objects.
- `svc_rdma_sq_wait()` reserves SQ entries with a fair ticket system.
- `svc_rdma_post_send()` posts the Send or WR chain and handles SQ accounting.
- `svc_rdma_map_reply_msg()` maps the non-RDMA-written part of a reply into Send SGEs or pulls it up into the header buffer.
- `svc_rdma_send_error_msg()` sends RPC/RDMA v1 `rdma_error` responses.
- `svc_rdma_sendto()` is the `svc_xprt_ops.xpo_sendto` implementation.
- `svc_rdma_result_payload()` lets upper-layer server code identify result payloads that should be sent via Write chunks.

## Control Flow

Send context allocation creates a persistently DMA-mapped transport-header buffer, an SGE array sized by the accepted device limits, a page ownership array, and a signaled Send WR. Each use resets the XDR stream, reply chunk context, SGE counters, WR chain pointer, and SQE count.

`svc_rdma_sendto()` rejects dead transports, obtains a send context, reserves space for fixed header fields, prepares Write-list RDMA Writes, optionally prepares a Reply chunk, fills fixed RPC/RDMA Reply fields, encodes absent Read list, Write list, and Reply chunk, then calls `svc_rdma_send_reply_msg()`. That helper maps or pulls up the Send portion, transfers reply pages into the send context, selects `IB_WR_SEND_WITH_INV` when a remote invalidation key is available, and posts the WR chain.

`svc_rdma_sq_wait()` first tries a lock-free SQ entry reservation. Contended callers take monotonically increasing tickets and wait in order for enough SQ space, ensuring each ticket advances the tail on success or close. Send completion returns SQ entries, queues asynchronous context release, unmaps SGEs, releases pages, releases Write/Reply chunk contexts, and closes the xprt on completion errors.

## Dependencies

The file depends on RDMA verbs, SUNRPC server `svc_rqst` reply buffers, parsed chunk list helpers, RDMA Write preparation/release in `svc_rdma_rw.c`, receive context metadata from `svc_rdma_recvfrom.c`, global workqueue and counters from `svc_rdma.c`, and tracepoints.

## Integration Points

`svc_rdma_transport.c` registers `svc_rdma_sendto()` and `svc_rdma_result_payload()` in `svc_rdma_ops`. `svc_rdma_backchannel.c` reuses `svc_rdma_map_reply_msg()` and `svc_rdma_post_send()` for reverse-direction Calls. `svc_rdma_rw.c` links Write and Reply chunk WRs into the send context and relies on Send completion ordering for cleanup. Generic SUNRPC invokes `svc_rdma_result_payload()` while encoding replies with eligible DDP payloads.

## Risks

- Send Queue accounting is central; every successful post or failure path must return exactly the reserved SQE count.
- Pull-up versus direct DMA mapping depends on inline size and SGE count; wrong decisions can exceed device SGE limits or header buffer length.
- Reply pages are detached from `svc_rqst` before return and released asynchronously, so all error paths must either transfer or release ownership.
- `IB_WR_SEND_WITH_INV` is used only when the receive path found one consistent R_key; misuse could invalidate unintended client memory.
- Error replies intentionally reset `sc_wr_chain` to the Send WR to avoid posting stale Write WRs.

## Test and Build Signals

Runtime coverage should exercise inline replies, pull-up replies, multi-SGE direct Send replies, result payload Write chunks, Reply chunks, Send With Invalidate, SQ starvation and wakeups, `ib_post_send()` partial failure, flushed Send completions, and RPC/RDMA error responses for invalid chunks. Tracepoints for SQ full/retry/post errors, Send pull-up, DMA map/unmap, and Send completion are the primary signals.
