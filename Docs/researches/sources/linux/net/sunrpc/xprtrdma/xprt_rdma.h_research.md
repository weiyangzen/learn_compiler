# Research: sources/linux/net/sunrpc/xprtrdma/xprt_rdma.h

## Purpose
`xprt_rdma.h` is the shared internal contract for the SUNRPC RPC-over-RDMA transport. It defines endpoint, request, reply, memory-registration, buffer, and transport state used by the RDMA transport implementation files, and declares the functions that connect the verbs layer, RPC/RDMA protocol marshalling, transport registration, and optional backchannel support.

## Important APIs/Data Structures
Key timing constants include `RDMA_RESOLVE_TIMEOUT`, `RPCRDMA_BIND_TO`, `RPCRDMA_INIT_REEST_TO`, `RPCRDMA_MAX_REEST_TO`, and `RPCRDMA_IDLE_DISC_TO`. `struct rpcrdma_ep` owns RDMA CM identity, protection domain, queue-pair attributes, negotiated inline sizes, memory registration capabilities, receive/send batching parameters, connection completion state, and notification state. `struct rpcrdma_regbuf` wraps a kmalloc buffer, DMA address, length, lkey, device, direction, and raw data pointer.

The request/reply path is represented by `struct rpcrdma_req`, `struct rpcrdma_rep`, and `struct rpcrdma_sendctx`. External memory registration is modeled by `struct rpcrdma_mr`, including the `ib_mr`, scatterlist, DMA direction, registration/invalidation work requests, completion state, and CID. `struct rpcrdma_buffer` owns pools/lists of requests, replies, MRs, send contexts, credits, and refresh work. `struct rpcrdma_xprt` embeds the generic `rpc_xprt` plus RDMA endpoint, buffers, reconnect work, timeout, and stats.

## Control Flow
The header lays out a transport flow where `xprt_rdma_init()` registers the transport, setup code creates an `rpcrdma_xprt`, endpoint functions connect/disconnect and post receives, buffer functions allocate request/reply resources, protocol functions marshal RPC calls into inline data and chunk lists, and FRWR functions register or invalidate external memory before and after sends. Replies are represented by `rpcrdma_rep` objects that are handed to `rpcrdma_reply_handler()` and then complete the matching RPC request.

## Dependencies
The file depends on Linux wait queues, spinlocks, atomics, krefs, workqueues, llist, RDMA CM and verbs headers, and SUNRPC headers for `rpc_xprt`, RPC/RDMA protocol types, completion IDs, transport parameters, and RDMA removal notifications.

## Integration Points
This header integrates `xprtrdma/verbs.c`, `frwr_ops.c`, `rpc_rdma.c`, `transport.c`, and optional `backchannel.c`. It also exposes `xprt_rdma_bc` and tunables such as `xprt_rdma_pad_optimize`, memory registration strategy, and max inline read/write settings.

## Risks
The main risks are lifetime and ordering errors around DMA mappings, posted receives, MR invalidation, and request/reply ownership transfer. Inline thresholds and segment caps directly affect interoperability and buffer sizing. Optional backchannel WR reservation changes resource accounting at transport creation time. Any consumer must preserve the pairing between RPC slots, RDMA replies, send contexts, and registered memory lists.

## Test/Build Signals
Build coverage comes from compiling SUNRPC RPC-over-RDMA with RDMA headers and optional `CONFIG_SUNRPC_BACKCHANNEL`. Useful validation signals include successful transport registration, connect/disconnect tests, NFS over RDMA traffic, MR registration/invalidation error paths, reply completion, stats output, and backchannel operation when enabled.
