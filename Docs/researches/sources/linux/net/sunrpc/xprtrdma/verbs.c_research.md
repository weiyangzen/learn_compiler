# Research: sources/linux/net/sunrpc/xprtrdma/verbs.c

## Purpose

`verbs.c` owns the client-side RDMA verbs layer for RPC/RDMA. It manages RDMA CM endpoints, QPs, CQs, PDs, Send and Receive completions, request/reply buffer pools, registered memory objects, DMA-mapped regbufs, receive posting, and connection teardown.

## Important APIs and Data Structures

- `rpcrdma_xprt_connect()` and `rpcrdma_xprt_disconnect()` create and destroy per-connection hardware resources.
- `rpcrdma_cm_event_handler()` maps RDMA CM events into connection status, wakeups, and forced disconnects.
- `rpcrdma_wc_send()` and `rpcrdma_wc_receive()` are Send and Receive completion handlers.
- `rpcrdma_sendctxs_create()`, `rpcrdma_sendctx_get_locked()`, and `rpcrdma_sendctx_put_locked()` manage the circular Send context queue.
- `rpcrdma_buffer_create()`, `rpcrdma_buffer_get()`, `rpcrdma_buffer_put()`, and `rpcrdma_buffer_destroy()` manage request/reply pools.
- `rpcrdma_req_setup()`, `rpcrdma_req_reset()`, `rpcrdma_req_destroy()`, `rpcrdma_rep_create()`, and `rpcrdma_rep_put()` manage per-RPC request and receive contexts.
- `rpcrdma_mrs_create()`, `rpcrdma_mrs_refresh()`, `rpcrdma_mr_get()`, and MR destroy paths manage FRWR memory registrations.
- `rpcrdma_regbuf_realloc()` and `__rpcrdma_regbuf_dma_map()` manage DMA buffers used by Sends and Receives.
- `rpcrdma_post_recvs()` refills the Receive Queue.

## Control Flow

Connection setup allocates an endpoint, resolves address and route, registers device-removal notification, queries device capabilities through FRWR helpers, creates CQs, initializes connection private data, allocates a PD, creates a QP, stores the endpoint on the transport, resets credits, posts initial Receives, calls `rdma_connect()`, waits for CM establishment, then creates Send contexts, per-request header buffers, MR pools, and write-pad resources.

RDMA CM events complete resolve waits, record connection errors, update negotiated inline thresholds on establishment, take an endpoint reference for the live connection, wake the connect worker, or force disconnect and drop the endpoint reference on disconnect/address change. Device-removal notification forces RPC-layer disconnect.

Receive completions sync the received regbuf for CPU access, fill the reply header buffer length and invalidation metadata, and call `rpcrdma_reply_handler()`. Send completions recycle all completed send contexts up to the signaled context and trigger forced disconnect on failed completions. Disconnect drains receive and send queues in the order required by RPC/RDMA, unmaps replies, resets requests, destroys MRs and Send contexts, drops endpoint references, and destroys the CM ID when the endpoint is gone.

Buffer creation preallocates `rpcrdma_req` slots with send and receive regbufs. Per-connection setup allocates DMA-mapped header regbufs for each request. Receive posting reuses or creates `rpcrdma_rep` objects, DMA maps their buffers, chains Receive WRs, posts them, and updates `re_receive_count`.

## Dependencies

The file depends on RDMA CM, IB verbs, SUNRPC address and xprt APIs, local protocol handling in `rpc_rdma.c`, FRWR implementation helpers, local structures in `xprt_rdma.h`, workqueues for MR refresh, and tracepoints. It also relies on module reference counting because endpoint objects can outlive ordinary call paths until CM/verbs cleanup completes.

## Integration Points

`transport.c` calls connect, disconnect, buffer create/destroy, buffer get/put, request setup/free, and stats-visible pool operations. `rpc_rdma.c` obtains MRs and send contexts here and receives replies through the completion path. FRWR code supplies device query, MR init/release, mapping, send, unmap, and write-pad setup. The generic RPC layer observes disconnects through `xprt_force_disconnect()` and `xprt_write_space()` wakeups.

## Risks

- Endpoint lifetime is protected by `kref`; CM events, Receive posting, draining, and disconnect must balance references exactly.
- `rpcrdma_xprt_drain()` open-codes drain order because ordinary QP drain order is not suitable; changing it can race reply processing and local invalidation.
- The Send context circular queue is wait-free but depends on producer/consumer serialization and memory barriers between head/tail updates.
- Receive posting uses `re_receiving` and completion signaling to avoid racing disconnect with concurrent refill.
- MRs on a request's registered list are discarded during reset because their hardware state is unknowable without successful completion.
- Regbuf mapping is direction-sensitive; `DMA_NONE` buffers cannot be mapped and must not be used as SGEs.

## Test and Build Signals

Coverage should include connection establishment and rejection, address/route resolution failures, device removal, reconnect loops, Send Queue pressure, Receive Queue refill, failed Receive and Send completions, MR exhaustion and refresh, request slot reuse, large-buffer reallocation, and teardown with outstanding RPCs. Tracepoints for CM events, connect/disconnect, post receives, completion handlers, MR creation, DMA map errors, and send context empty queues are key diagnostics.
