# Research: sources/linux/net/sunrpc/xprtrdma/svc_rdma_backchannel.c

## Purpose

`svc_rdma_backchannel.c` implements reverse-direction RPC support for RPC/RDMA on the server side. It lets a server-side RDMA connection carry callback RPC Calls back to the client and processes incoming Replies to those callbacks.

## Important APIs and Data Structures

- `svc_rdma_handle_bc_reply()` matches an incoming backchannel Reply by XID, copies its inline payload into the waiting `rpc_rqst`, updates credits, and completes the request.
- `rpcrdma_bc_send_request()` builds a minimal `rdma_msg` RPC/RDMA header with empty chunk lists and posts the reverse-direction Call.
- `xprt_rdma_bc_allocate()` and `xprt_rdma_bc_free()` allocate one-page send buffers and separate receive buffers for backchannel RPC tasks.
- `xprt_rdma_bc_send_request()` is the `rpc_xprt_ops.send_request` implementation for the backchannel xprt.
- `xprt_setup_rdma_bc()` creates and attaches an `rpc_xprt` to an existing server `svc_xprt`.
- `xprt_rdma_bc` is the registered backchannel transport class.

## Control Flow

For inbound backchannel replies, the receive path identifies a reverse-direction Reply and calls `svc_rdma_handle_bc_reply()`. The function locks the backchannel transport queue, looks up the request by XID from the RPC/RDMA header, validates destination buffer size, copies the received inline payload, pins the request, updates the congestion window from the server-provided credits, completes the task, unpins it, and marks the receive buffer consumed.

For outbound reverse-direction Calls, the RPC scheduler allocates a page-sized call buffer and receive buffer. `xprt_rdma_bc_send_request()` validates the parent service xprt is alive, then `rpcrdma_bc_send_request()` obtains a `svc_rdma_send_ctxt`, encodes the fixed RPC/RDMA header with absent Read, Write, and Reply chunks, records transmit time, maps the reply message using the normal server Send mapping path, pins the page backing `rq_buffer`, and posts the Send WR. Failure returns `-ENOTCONN` and closes the service xprt.

## Dependencies

The file depends on SUNRPC backchannel transport operations, `svc_rdma_send_ctxt` allocation and posting from `svc_rdma_sendto.c`, parsed-chunk-list helpers from `svc_rdma_pcl.c`, address formatting and stats from `transport.c`, and local RDMA transport structures in `xprt_rdma.h`. It uses RPC/RDMA wire constants and tracepoints for diagnostics.

## Integration Points

`svc_rdma_recvfrom.c` detects reverse-direction Replies and invokes `svc_rdma_handle_bc_reply()`. Generic RPC backchannel setup calls `xprt_setup_rdma_bc()` through the `xprt_rdma_bc` class registered by `transport.c`. The Send path reuses `svc_rdma_map_reply_msg()` and `svc_rdma_post_send()` instead of maintaining a separate RDMA posting implementation.

## Risks

- Backchannel messages intentionally do not support chunks, so large callback payloads or future chunked callbacks would need new protocol handling.
- `xprt_rdma_bc_allocate()` rejects call buffers larger than one page; callers must size callbacks accordingly.
- The send path takes an extra page reference so Send completion can safely release it after retransmit windows; incorrect ownership would leak or prematurely free the page.
- Credit updates use backchannel-specific maximums and must remain separate from forward-channel server credits.
- A missing or dead parent `svc_xprt` turns send failure into connection close.

## Test and Build Signals

Build coverage requires `CONFIG_SUNRPC_BACKCHANNEL` users and RPC/RDMA backchannel symbols. Runtime coverage should include NFSv4 callback traffic over RDMA, callback retransmission, credit updates from backchannel replies, parent connection shutdown while callbacks are pending, and buffer-size rejection for oversized callback requests. Tracepoints in `rpcrdma` help confirm header construction and Send completion behavior.
