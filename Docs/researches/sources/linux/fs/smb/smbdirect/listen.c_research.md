# Research: sources/linux/fs/smb/smbdirect/listen.c

## Purpose
Implements SMB Direct listening sockets over RDMA CM. It transitions a created socket into listening state, handles incoming RDMA connect requests, enforces backlog and device-policy checks, creates per-connection accepting sockets, and starts server-side accept negotiation.

## Important APIs/data structures
- `smbdirect_socket_listen()` is the exported API for starting RDMA listen on a bound SMB Direct socket.
- `smbdirect_listen_rdma_event_handler()` handles listener RDMA CM events.
- `smbdirect_listen_connect_request()` validates and converts an RDMA connect request into a new `struct smbdirect_socket`.
- Listener state lives in `sc->listen.pending`, `sc->listen.ready`, `sc->listen.backlog`, `sc->listen.wait_queue`, and each child socket's `accept.listener`.

## Control flow
`smbdirect_socket_listen()` validates backlog and socket state, sets `SMBDIRECT_SOCKET_LISTENING`, installs the listener RDMA event handler under the RDMA handler lock, calls `rdma_listen()`, and records the backlog.

The listener event handler expects `RDMA_CM_EVENT_CONNECT_REQUEST`. For that event it detaches the new RDMA CM ID from the listener's context and installs a placeholder handler until an accepting socket owns it. Unexpected events or error status schedule listener cleanup and return an error when the caller must destroy a new CM ID.

`smbdirect_listen_connect_request()` rejects devices without FRWR or with the wrong requested IB/iWARP policy, checks pending plus ready sockets against backlog, creates an accepting socket around the new RDMA CM ID, copies logging and socket parameters, enqueues the child in the listener pending list, and calls `smbdirect_accept_connect_request()`. On failure it removes the child, detaches the new RDMA ID so the caller owns destruction, and releases the child socket.

## Dependencies
The file depends on `internal.h` for socket creation, FRWR support, accept negotiation, cleanup, and logging. It uses RDMA CM event handling, RDMA protocol helpers, list operations, spinlocks, and listener wait queues.

## Integration points
Upper layers call `smbdirect_socket_bind()` from `socket.c` before `smbdirect_socket_listen()`. Accepted child sockets flow into `accept.c`, which moves them from pending to ready after negotiation request validation. `smbdirect_socket_accept()` later dequeues the ready child. Listener cleanup in `socket.c` walks pending and ready child lists and releases them.

## Risks
Backlog enforcement counts pending and ready lists under the listener lock but uses strict `>` comparisons; boundary behavior should be checked against intended backlog semantics. RDMA CM ID ownership is delicate: once a connect request arrives, the new ID must either be attached to an accepting socket or returned as an error for RDMA CM to destroy. Policy checks duplicate client-side checks and must remain aligned with `connect.c`. Child sockets inherit logging and parameters by copy, so subsequent listener parameter changes would not affect already pending children.

## Test/build signals
Build signals include exported listen symbol and RDMA CM handler signatures. Runtime tests should cover listen on created and invalid states, backlog zero/defaulting, full backlog, FRWR-unsupported devices, IB-only and iWARP-only policy filters, connect-request success, accept setup failure, listener cleanup with pending/ready children, and unexpected RDMA events.
