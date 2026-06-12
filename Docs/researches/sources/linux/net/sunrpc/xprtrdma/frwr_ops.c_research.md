# Research: sources/linux/net/sunrpc/xprtrdma/frwr_ops.c

## Purpose
`frwr_ops.c` implements RPC/RDMA Fast Registration Work Request memory registration. It maps XDR buffers into RDMA Memory Regions, posts chained FastReg and Send work requests, handles local and remote invalidation, sizes endpoint capabilities from RDMA device attributes, and creates the write-pad MR used by RDMA Write chunks.

## Important APIs/data structures
- MR lifecycle: `frwr_mr_init()`, `frwr_mr_release()`, `frwr_reset()`, and internal `frwr_mr_put()`/`frwr_mr_unmap()`.
- Device capability setup: `frwr_query_device()`.
- Mapping and send: `frwr_map()` and `frwr_send()`.
- Invalidation: `frwr_reminv()`, `frwr_unmap_sync()`, `frwr_unmap_async()`, and completion handlers for FastReg and LocalInv work completions.
- Write-pad setup: `frwr_wp_create()`.
- Key data structures are `struct rpcrdma_mr`, `struct rpcrdma_ep`, `struct rpcrdma_req`, `struct rpcrdma_xprt`, `struct ib_mr`, `struct ib_reg_wr`, `struct ib_send_wr`, and scatterlists.

## Control flow
- `frwr_query_device()` validates FRWR capability, chooses MR type (`IB_MR_TYPE_MEM_REG` or `IB_MR_TYPE_SG_GAPS`), computes maximum FR depth, send/receive work request capacity, receive batching, and maximum RDMA segments.
- `frwr_mr_init()` allocates a scatterlist sized to endpoint FR depth, allocates an IB MR from the protection domain, initializes completion state, and records completion IDs.
- `frwr_map()` walks the XDR cursor through head, page list, and tail data, filling scatterlist entries up to endpoint depth. It DMA maps the SG list, maps it into the IB MR, tags IOVA with the RPC XID, increments the rkey, and prepares an `IB_WR_REG_MR`.
- `frwr_send()` chains each registered MR's FastReg WR in front of the request Send WR and posts the whole chain once. It signals sends when required by request references or send-batch accounting.
- Remote invalidation via `frwr_reminv()` removes the matching MR from a request list and returns it to the request free list without posting a local invalidate.
- `frwr_unmap_sync()` and `frwr_unmap_async()` pop registered MRs, chain `IB_WR_LOCAL_INV` work requests, post them, and either wait for completion or complete the RPC request from the final completion.
- Completion handlers return successful MRs to the request free list and force disconnect on flushed or failed work completions.
- `frwr_wp_create()` registers a small receive-side write-pad buffer and stores the MR on the endpoint.

## Dependencies
- RDMA core APIs: `ib_alloc_mr()`, `ib_dereg_mr()`, `ib_dma_map_sg()`, `ib_dma_unmap_sg()`, `ib_map_mr_sg()`, `ib_update_fast_reg_key()`, and `ib_post_send()`.
- RPC/RDMA structures, constants, and helper functions from `xprt_rdma.h`.
- Linux scatterlist, page, DMA direction, completion, and tracepoint facilities.
- XDR buffer layout and cursor flags used to divide head, pages, and tail into RDMA segments.

## Integration points
- RPC/RDMA marshalling calls `frwr_map()` for chunks and then `frwr_send()` to transmit the RPC call.
- Reply processing calls `frwr_reminv()` or local invalidation helpers before completing or releasing request buffers.
- Endpoint connection setup calls `frwr_query_device()` to size queues and `frwr_wp_create()` when write chunks need padding.
- Backchannel replies also use `frwr_send()`.

## Risks
- The source snapshot contains an apparent duplicated comment line in `frwr_query_device()` and duplicated documentation text; compile should verify the comment block remains syntactically valid.
- MR state spans DMA mapping, IB MR mapping, rkey updates, request lists, and completion callbacks; failures must unmap and recycle exactly once.
- Unsigned send queue accounting in `frwr_send()` must not underflow when `num_wrs` exceeds `re_send_count`.
- The async invalidation path completes RPC requests from the final LocalInv completion; if posting fails before that final WR, the request must be unpinned and the connection forced down.
- Device capability calculations must reserve enough WRs for backchannel, drain WRs, and all FRWR register/invalidate operations; underestimation can overflow provider queues.
- SG-gap behavior changes how head/pages/tail are split into MRs, so non-contiguous XDR buffers need explicit coverage.

## Test/build signals
- Build should cover RDMA devices with and without `IBK_SG_GAPS_REG` capability.
- Unit-style tests should exercise mapping head-only, pages-only, tail-only, mixed buffers, small FR depth requiring multiple MRs, remote invalidation, sync invalidation, async invalidation, and write-pad MR creation.
- Runtime signals include `xprtrdma_mr_map`, `xprtrdma_mr_fastreg`, `xprtrdma_mr_localinv`, post-send errors, and forced disconnect tracepoints on failed completions.
