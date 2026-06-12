# Research: sources/linux/fs/smb/server/connection.c

## Purpose
This file owns ksmbd connection lifecycle, global connection tracking, request queue accounting, connection receive/write loops, transport initialization/destruction, procfs client reporting, and deferred connection release.

## Important APIs/Data Structures
Important globals are `conn_list`, `conn_list_lock`, `ksmbd_conn_wq`, and `default_conn_ops`. Public APIs include `ksmbd_conn_alloc()`, `ksmbd_conn_free()`, `ksmbd_conn_get()`, `ksmbd_conn_put()`, request enqueue/dequeue helpers, `ksmbd_conn_wait_idle*()`, `ksmbd_conn_write()`, RDMA read/write wrappers, `ksmbd_conn_handler_loop()`, callback registration, request-count references, and transport init/destroy.

## Control Flow
Allocation initializes negotiation state, NLS/Unicode maps, sessions xarray, request lists, IDA state, waitqueues, locks, and refcounts. The handler loop reads the 4-byte RFC1002 header, validates PDU size against state-dependent limits, allocates a request buffer, reads the full PDU, validates SMB framing, and dispatches through `default_conn_ops.process_fn`. On exit it marks the connection releasing, waits for request references, unloads NLS/Unicode state, calls termination callbacks, disconnects transport, and drops the module reference. Shutdown walks the global hash, marks connections exiting, shuts down transports, and waits until sessions drain.

## Dependencies
Dependencies include TCP/RDMA transport modules, server configuration, SMB common framing helpers, request work management, IDA management, procfs helpers, kernel workqueues, waitqueues, module refs, NLS, Unicode, and connection locks.

## Integration Points
Transports attach a `struct ksmbd_transport` to each connection and provide read/write/shutdown/free operations. SMB protocol code registers process/terminate callbacks. Session management stores sessions in the connection xarray and participates in multi-channel teardown.

## Risks
This is concurrency-sensitive. Refcounted release is deferred to a workqueue because transport freeing may sleep; incorrect direct freeing would break RCU/non-sleeping contexts. PDU length validation protects allocation size. Shutdown must avoid racing connection release or regressing already releasing state.

## Test/Build Signals
Build signals include TCP-only and RDMA-enabled builds plus procfs variants. Runtime signals include connection establishment, malformed/oversized PDU rejection, graceful server shutdown with active requests, idle/deadtime disconnects, and `/proc` client reporting when enabled.
