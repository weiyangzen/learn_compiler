# Research: sources/linux/fs/smb/smbdirect/socket.c

## Purpose
Owns SMB Direct socket lifecycle, public socket creation/configuration APIs, cleanup scheduling, synchronous destruction, binding, shutdown, release reference handling, and generic credit waiting. It is the central state-transition and resource-teardown file for the transport.

## Important APIs/data structures
- Creation/init: `smbdirect_socket_init_new()`, `smbdirect_socket_create_kern()`, `smbdirect_socket_init_accepting()`, and `smbdirect_socket_create_accepting()`.
- Configuration: `smbdirect_socket_set_initial_parameters()`, `smbdirect_socket_get_current_parameters()`, `smbdirect_socket_set_kernel_settings()`, and `smbdirect_socket_set_logging()`.
- Lifecycle: `__smbdirect_socket_schedule_cleanup()`, `smbdirect_socket_destroy_sync()`, `smbdirect_socket_bind()`, `smbdirect_socket_shutdown()`, and `smbdirect_socket_release()`.
- Utility: `smbdirect_frwr_is_supported()` and `smbdirect_socket_wait_for_credits()`.
- State is carried by `struct smbdirect_socket` from `socket.h`, including status, first error, RDMA CM ID, work items, listener child lists, queues, counters, and references.

## Control flow
New sockets are zero-initialized through `smbdirect_socket_init()` in `socket.h`, then client sockets create an RDMA CM ID and accepting sockets attach to an already provided CM ID. Configuration APIs are valid only in `SMBDIRECT_SOCKET_CREATED`.

`__smbdirect_socket_schedule_cleanup()` records the first error, disables non-cleanup work without waiting, clears keepalive state, recursively schedules cleanup on listener children, maps the current status to an error/disconnect status, wakes all wait queues, and queues `disconnect_work` on the cleanup workqueue.

`smbdirect_socket_cleanup_work()` performs the asynchronous disconnect transition. For sockets that reached negotiation or connected state, it sets `SMBDIRECT_SOCKET_DISCONNECTING` and calls `rdma_disconnect()` under the RDMA handler lock; for earlier states it moves directly to disconnected. It wakes all waiters again.

`smbdirect_socket_destroy_sync()` disables cleanup work, schedules a normal shutdown if no error exists, runs cleanup if necessary, waits for `SMBDIRECT_SOCKET_DISCONNECTED`, then calls `smbdirect_socket_destroy()`. Destruction disables all work synchronously, locks the RDMA handler, drains the QP, detaches and releases listener children, drains receive reassembly buffers, destroys MR list, QP, RDMA CM ID, and memory pools, and sets `SMBDIRECT_SOCKET_DESTROYED`.

Reference release expects one frontend disconnect reference and one destroy reference for heap sockets; dropping them triggers synchronous destroy and then free. `smbdirect_socket_wait_for_credits()` atomically reserves credits or sleeps until enough credits are available or status changes.

## Dependencies
The file depends on `internal.h` for private prototypes, workqueue globals, connection teardown helpers, and logging. It uses RDMA CM APIs, IB QP drain/destroy coordination, krefs, workqueues, wait queues, atomics, spinlocks, and list operations.

## Integration points
All connection paths call creation/configuration functions here. `listen.c`, `accept.c`, `connect.c`, `connection.c`, `mr.c`, and `rw.c` schedule cleanup through this file. `connection.c`, `mr.c`, and `rw.c` use `smbdirect_socket_wait_for_credits()` for send/MR/RW flow control. Upper SMB code uses exported create, bind, config, shutdown, and release functions.

## Risks
Lifecycle correctness depends on the first error being set exactly once and all wait queues being woken when status changes. Cleanup can be scheduled from interrupt-like completion contexts, so the scheduling path avoids blocking work-disables, while destruction later uses synchronous disables. RDMA handler locking coordinates `rdma_disconnect()`, event handlers, QP drain, and CM ID destruction; wrong ordering can hang waiting for disconnect or race callbacks. Listener destruction must detach child sockets before release to avoid dangling `accept.listener`. `smbdirect_socket_release()` warns if disconnect kref is not exactly one, so additional frontend references are not currently modeled.

## Test/build signals
Build signals include exported symbols, RDMA CM creation and locking APIs, kref callback prototypes, and all referenced connection teardown helpers. Runtime coverage should include create/config/bind/listen/connect/accept sockets, cleanup from every status range, device removal forced-disconnected status, listener cleanup with children, pending reassembly drain, MR/QP/mempool teardown, synchronous release, and credit wait interruption/status-change paths.
