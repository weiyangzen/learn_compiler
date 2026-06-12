# Research: sources/linux/net/sunrpc/xprtrdma/transport.c

## Purpose

`transport.c` is the client-side SUNRPC transport switch implementation for RPC/RDMA. It registers the RDMA xprt class, creates client transports, handles connect/reconnect scheduling, allocates request slots and buffers, sends marshaled requests, exposes debug tunables and transport stats, and registers the RDMA backchannel class.

## Important APIs and Data Structures

- Tunables include `xprt_rdma_slot_table_entries`, `xprt_rdma_max_inline_read`, `xprt_rdma_max_inline_write`, `xprt_rdma_memreg_strategy`, and `xprt_rdma_pad_optimize`.
- `xprt_setup_rdma()` allocates and initializes an `rpc_xprt` plus embedded `rpcrdma_xprt`.
- `xprt_rdma_connect_worker()` performs background endpoint connection and wakes pending RPC tasks.
- `xprt_rdma_alloc_slot()` and `xprt_rdma_free_slot()` manage `rpcrdma_req` request slots.
- `xprt_rdma_allocate()` and `xprt_rdma_free()` provide per-RPC call and reply buffers.
- `xprt_rdma_send_request()` calls the protocol marshal path and posts the request.
- `xprt_rdma_procs` is the `rpc_xprt_ops` table.
- `xprt_rdma_init()` and `xprt_rdma_cleanup()` register/unregister transport classes and debug sysctls.

## Control Flow

Transport setup validates the destination address length, takes a module reference, allocates an RPC xprt with RDMA-private storage, initializes timeouts and ops, stores the server address as TCP-compatible metadata, formats display addresses, creates the initial RPC/RDMA buffer pool, initializes delayed connect work, and sets maximum payload.

Connect is asynchronous. `xprt_rdma_connect()` takes the connect lock, computes reconnect delay if the prior endpoint failed, and queues `xprt_rdma_connect_worker()`. The worker optionally enters `PF_MEMALLOC` for swapper transports, calls `rpcrdma_xprt_connect()`, updates connect stats and connected state on success, disconnects on failure, unlocks the connect lock, and wakes pending tasks.

Request sending requires a connected transport and congestion slot. `xprt_rdma_send_request()` handles backchannel replies specially when enabled, marshals via `rpcrdma_marshal_req()`, drops the connection if the connect cookie indicates stale state, posts via `frwr_send()`, accounts transmitted bytes, and closes the connection for no-reply RPCs to reset credits.

Slot allocation pulls `rpcrdma_req` objects from the buffer pool and uses the generic backlog if none are available, with a recheck to close the race between pool release and task sleep. Buffer allocation ensures registered send/receive buffers are large enough for the current RPC.

## Dependencies

The file depends on generic SUNRPC xprt APIs, rpcbind, seq-file stats, module and sysctl infrastructure, local buffer and endpoint management in `verbs.c`, protocol marshaling in `rpc_rdma.c`, FRWR send/unmap helpers, optional backchannel operations, and tracepoints.

## Integration Points

`xprt_rdma_procs` is consumed by the SUNRPC client scheduler. `xprt_rdma_init()` registers both the forward RDMA class and `xprt_rdma_bc`. `verbs.c` provides `rpcrdma_buffer_create()`, connect/disconnect, and buffer teardown. `rpc_rdma.c` builds protocol messages and handles replies posted by the verbs receive path. Debug sysctls under `sunrpc` tune connection behavior when `CONFIG_SUNRPC_DEBUG` is enabled.

## Risks

- `xprt_rdma_send_request()` suppresses retransmit to maintain RPC/RDMA credits; stale connect-cookie handling intentionally closes the connection.
- Slot allocation backlog handling has a narrow race mitigated by rechecking the pool after queueing.
- Buffer reallocation changes DMA mapping state and bumps hardway registration stats; callers must tolerate `-ENOMEM` retry.
- Connection timeout tuning replaces the xprt timeout pointer with an embedded copy, so lifetime must remain tied to `rpcrdma_xprt`.
- No-reply RPCs are incompatible with credit accounting and force reconnect.

## Test and Build Signals

Build coverage requires `CONFIG_SUNRPC_XPRT_RDMA`, optional `CONFIG_SUNRPC_DEBUG`, and optional backchannel support. Runtime coverage should include mount/connect success, rpcbind port updates, reconnect after timeout, request slot exhaustion, buffer growth for large RPCs, stats output, sysctl registration, injected disconnects, and backchannel setup. `/proc/net/rpc/*` transport stats and `xprtrdma` tracepoints are key signals.
