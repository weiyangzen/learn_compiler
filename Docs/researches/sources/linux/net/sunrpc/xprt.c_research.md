# Research: sources/linux/net/sunrpc/xprt.c

## Purpose
`xprt.c` is the generic SunRPC client transport core. It registers transport implementations, creates and destroys `rpc_xprt` instances, manages request slots, serializes writes, tracks pending requests by XID, handles timeouts and retransmission state, maintains congestion control, schedules connect/disconnect/autoclose work, and coordinates request transmit/receive queues.

## Important APIs/data structures
- Transport class registry: `xprt_register_transport()`, `xprt_unregister_transport()`, `xprt_find_transport_ident()`, and `xprt_create_transport()`.
- Write serialization and congestion APIs: `xprt_reserve_xprt()`, `xprt_reserve_xprt_cong()`, `xprt_release_xprt()`, `xprt_release_xprt_cong()`, `xprt_request_get_cong()`, `xprt_release_rqst_cong()`, and `xprt_adjust_cwnd()`.
- Connection and timeout APIs: `xprt_connect()`, `xprt_lock_connect()`, `xprt_unlock_connect()`, `xprt_force_disconnect()`, `xprt_conditional_disconnect()`, `xprt_disconnect_done()`, `xprt_reconnect_delay()`, `xprt_reconnect_backoff()`, and `xprt_adjust_timeout()`.
- Request lookup/completion APIs: `xprt_lookup_rqst()`, `xprt_pin_rqst()`, `xprt_unpin_rqst()`, `xprt_update_rtt()`, `xprt_complete_rqst()`, and wait helpers for replies.
- Queue/slot APIs: `xprt_add_backlog()`, `xprt_add_backlog_noncongested()`, `xprt_wake_up_backlog()`, `xprt_alloc_slot()`, `xprt_free_slot()`, `xprt_reserve()`, `xprt_retry_reserve()`, and `xprt_release()`.
- Lifecycle APIs: `xprt_alloc()`, `xprt_free()`, `xprt_get()`, `xprt_put()`, `xprt_cleanup_ids()`, and sysfs state helpers for online/offline/delete.
- Core state lives in `struct rpc_xprt`, `struct rpc_rqst`, wait queues, free slot lists, `xmit_queue`, red-black receive queue, transport state bits, krefs, and IDA-assigned IDs.

## Control flow
- Transport modules register an `xprt_class`; `xprt_create_transport()` finds the class by identifier, calls its `setup()` method, initializes timers/work, validates and stores the server name, and registers debugfs.
- A task reserves a request slot via `xprt_reserve()` or `xprt_retry_reserve()`. If a slot is available, `xprt_request_init()` assigns the transport, XID, connect cookie, buffers, and timeout state.
- Before transmit, `xprt_prepare_transmit()` obtains the transport write lock through transport ops. `xprt_transmit()` drains `xmit_queue`, pins each request while unlocked, calls `xprt_request_transmit()`, updates stats, and wakes the sending queue.
- Requests are inserted into receive tracking before waiting. Replies are matched by XID in `xprt_lookup_rqst()`, pinned during receive processing, and completed with `xprt_complete_rqst()`, which updates RTT state and wakes the owning task.
- Timeouts are handled by request timers and `xprt_adjust_timeout()`, which grows minor timeouts, resets major timeout windows, and resets RTT estimates after major timeout.
- Disconnect paths set close state, schedule `xprt_autoclose()` or transport reconnect operations, wake pending tasks as needed, and rely on connect cookies to decide whether retransmission is needed.
- `xprt_release()` removes the task from transmit/receive queues, releases transport write ownership, calls transport-specific request cleanup, frees buffers and credentials, and returns or frees the request slot.

## Dependencies
- RPC scheduler wait queues and task state bits from the SunRPC scheduler.
- Transport implementation callbacks in `struct rpc_xprt_ops`, including setup, send, connect, close, destroy, slot allocation, and buffer handling.
- RTT helpers from `timer.c` and authentication hooks such as `rpcauth_xmit_need_reencode()`.
- Backchannel support when `CONFIG_SUNRPC_BACKCHANNEL` is enabled.
- Workqueues, timers, krefs, IDA, RCU, spinlocks, red-black trees, and network namespace reference tracking.
- Debugfs and sysfs integration through local `sysfs.h` and debug registration helpers.

## Integration points
- Socket, RDMA, and other transport modules plug into this file by registering `xprt_class` instances.
- RPC clients and tasks use the reserve, transmit, wait, complete, and release functions as the generic lifecycle for each RPC call.
- `xprtmultipath.c` manages collections of `rpc_xprt` instances, while this file owns each transport's per-request state and online/offline/delete primitives.
- Sysfs calls `xprt_create_transport()`, `xprt_force_disconnect()`, and online/offline/delete helpers for runtime transport management.
- Backchannel code uses request initialization, completion, and preallocated request paths for reverse-direction RPCs.

## Risks
- The source snapshot contains apparent duplicated or malformed lines, including duplicated debug output and a duplicated `return true`; these are build-quality warning signs.
- Correctness depends on careful ordering between `transport_lock`, `reserve_lock`, `queue_lock`, state bits, timers, and workqueue callbacks. Lock inversion or missed bit clearing can deadlock RPC tasks.
- Request pinning protects receive work from request teardown; missing pin/unpin balance can lead to use-after-free or stalled release.
- Connect cookies are central to retransmission after disconnect; stale cookies can cause either unnecessary retransmits or missed retransmits.
- Dynamic slot allocation occurs under memory pressure-sensitive RPC contexts; allocation failures must leave queue and `num_reqs` state consistent.
- Congestion control and write-space state interact with scheduler wakeups; missed wakeups can leave tasks asleep even when slots or write space are available.

## Test/build signals
- Build should cover backchannel and non-backchannel configurations, multiple transport modules, and debug/sysfs enabled builds.
- Functional tests should exercise transport registration, request slot exhaustion and backlog wakeup, dynamic slot growth/shrink, send failures, retransmit after disconnect, RTT timeout adjustment, and transport destruction while requests are pending.
- Runtime signals include transport stats (`sends`, `recvs`, queue utilization), tracepoints around reserve/transmit/complete/disconnect, and absence of stuck tasks on `binding`, `sending`, `pending`, or `backlog` queues.
