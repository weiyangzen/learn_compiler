# Research: sources/linux/net/sunrpc/xprtrdma/rpc_rdma.c

## Purpose

`rpc_rdma.c` is the client-side RPC-over-RDMA protocol core. It chooses inline versus chunked transfer modes, marshals RPC/RDMA Call headers, registers memory for Read, Write, and Reply chunks, prepares Send SGEs, decodes RPC/RDMA replies, manages credit grants, and completes matched `rpc_rqst` objects back into the SUNRPC scheduler.

## Important APIs and Data Structures

- `rpcrdma_set_max_header_sizes()` derives usable inline send/receive payload limits from endpoint inline sizes and the largest possible RPC/RDMA header.
- `rpcrdma_marshal_req()` is the primary transmit-side protocol entry point. It selects `rdma_msg` or `rdma_nomsg`, builds Read/Write/Reply chunk lists, and prepares Send SGEs.
- `rpcrdma_prepare_send_sges()` attaches a `rpcrdma_sendctx` and builds the Send WR SGE array for header, head iov, page list, and tail iov content.
- `rpcrdma_reply_handler()` is the receive-side protocol entry point. It parses the fixed header, matches by XID, updates credits, handles remote invalidation, and completes or defers completion.
- `rpcrdma_complete_rqst()`, `rpcrdma_decode_msg()`, `rpcrdma_decode_nomsg()`, and `rpcrdma_decode_error()` reconstruct RPC replies for the upper RPC layer.
- Key structures are `struct rpcrdma_xprt`, `struct rpcrdma_ep`, `struct rpcrdma_req`, `struct rpcrdma_rep`, `struct rpcrdma_mr`, `struct rpcrdma_sendctx`, `struct xdr_buf`, and the local `struct rpcrdma_xdr_cursor`.

## Control Flow

Send flow starts in `rpcrdma_marshal_req()`. It allocates sparse receive pages if needed, initializes the XDR stream over the transport header buffer, writes fixed RPC/RDMA fields, determines whether DDP is allowed by the auth flavor, chooses response chunking from the receive buffer shape, then chooses request chunking from send size, page-list SGE pressure, and `XDRBUF_WRITE`. It then encodes the Read list, Write list, and Reply chunk before preparing the Send WR SGEs.

Memory registration is performed by `rpcrdma_mr_prepare()`, which reuses request-local MRs first, falls back to the transport MR pool, maps with `frwr_map()`, and schedules MR refresh plus buffer-space wait on exhaustion. For inline calls, data is either pulled up into the head buffer or mapped as separate SGEs. For Read chunks, page payloads are registered and only the non-payload inline parts are sent.

Receive flow starts at `rpcrdma_reply_handler()`. It decodes the fixed header, recognizes reverse-direction calls if backchannel support is enabled, pins the matching request, clamps credits, stores the reply context, processes Send With Invalidate, and either starts asynchronous local invalidation via `frwr_unmap_async()` or drops the request reference through `rpcrdma_reply_done()`. Completion decodes the variable chunk lists, scatters inline reply data with `rpcrdma_inline_fixup()`, and calls `xprt_complete_rqst()`.

## Dependencies

The file depends on Linux SUNRPC request structures, XDR helpers, RPC auth flags, RDMA verbs DMA mapping APIs, RPC/RDMA wire constants from `rpc_rdma.h`, local transport definitions in `xprt_rdma.h`, FRWR helpers such as `frwr_map()`, `frwr_send()`, `frwr_unmap_async()`, and tracepoints in `trace/events/rpcrdma.h`.

## Integration Points

`transport.c` calls `rpcrdma_marshal_req()` from the `rpc_xprt_ops.send_request` path and `xprt_rdma_free()` relies on `frwr_unmap_sync()` if registered MRs remain. `verbs.c` invokes `rpcrdma_reply_handler()` from Receive completions and uses `rpcrdma_sendctx_unmap()` from Send completion recycling. Backchannel handling integrates through `rpcrdma_bc_receive_call()` when `CONFIG_SUNRPC_BACKCHANNEL` is enabled. Credit updates feed the generic RPC congestion window.

## Risks

- Chunk selection is tightly coupled to inline thresholds, device SGE limits, auth privacy/integrity restrictions, and upper-layer `xdr_buf` flags.
- The code supports only limited chunk-list combinations, so expanding protocol coverage can break assumptions in encode/decode paths.
- Send completion, local invalidation completion, and request pinning use `kref` ordering; premature unmap or completion can expose DMA or lifetime bugs.
- `rpcrdma_inline_fixup()` redirects iov bases into receive buffers and copies only page-list content, so buffer ownership and alignment have to remain stable.
- Credit grant zero is coerced to one to avoid deadlock; credit clamping must stay consistent with endpoint request limits.

## Test and Build Signals

Build coverage requires `CONFIG_SUNRPC_XPRT_RDMA` and RDMA core headers. Runtime signals include `xprtrdma:*` tracepoints for marshal failures, chunk encoding, reply header errors, Send/Receive completions, and stats printed by the transport. Useful functional coverage includes NFS/RDMA small inline calls, large write calls using Read chunks, large read replies using Write chunks, `rdma_nomsg` Reply chunks, auth flavors that disable DDP, reconnect after timeout, and backchannel traffic when enabled.
