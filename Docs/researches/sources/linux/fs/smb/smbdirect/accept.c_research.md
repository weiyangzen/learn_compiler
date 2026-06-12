# Research: sources/linux/fs/smb/smbdirect/accept.c

## Purpose
Implements the server-side half of an SMB Direct connection after a listening RDMA CM endpoint receives a connect request. It accepts the RDMA connection, waits for the client negotiation request, validates and applies negotiated SMB Direct limits, optionally parks the new socket on the listener's ready queue, and sends the negotiation response that transitions the accepted socket to normal data transfer.

## Important APIs/data structures
- `smbdirect_accept_connect_request()` is the entry from `listen.c` for a newly created accepting `struct smbdirect_socket`.
- `smbdirect_socket_accept()` is the exported accept-style API that returns a ready accepted socket to the upper SMB layer.
- `smbdirect_accept_negotiate_finish()` sends `struct smbdirect_negotiate_resp` and either completes negotiation or disconnects on a nonzero NT status.
- `struct smbdirect_negotiate_req` and `struct smbdirect_negotiate_resp` from `pdu.h` carry SMB Direct version, credit, size, and status fields.
- `struct smbdirect_socket` fields used heavily here include `status`, `parameters`, `rdma`, `ib`, `connect.work`, `listen.ready`, `accept.listener`, `recv_io`, `send_io`, and `idle`.

## Control flow
`smbdirect_accept_connect_request()` starts from `SMBDIRECT_SOCKET_CREATED`, clamps server RDMA depth against device limits, negotiates peer RDMA resources, initializes send/local/RDMA-write credits, creates the QP and memory pools, posts one receive buffer for the negotiation request, then calls `rdma_accept()`. It sets the RDMA expected event to `RDMA_CM_EVENT_ESTABLISHED` and starts a negotiation timeout.

Receive completion is handled by `smbdirect_accept_negotiate_recv_done()`, which DMA-syncs the posted buffer and appends it to the reassembly queue only if it contains a full negotiate request. It deliberately defers parsing to `smbdirect_accept_negotiate_recv_work()` because completions can arrive before the RDMA established event.

`smbdirect_accept_rdma_event_handler()` handles `RDMA_CM_EVENT_ESTABLISHED`, switches the socket to `SMBDIRECT_SOCKET_NEGOTIATE_NEEDED`, installs the connected RDMA event handler, and queues negotiation work if the request has already arrived. The negotiation worker validates version range, nonzero requested credits, minimum receive size, and minimum fragmented size, then updates local `parameters` and credit targets. If the socket is still attached to a listener, the worker moves it from `listen.pending` to `listen.ready` and waits for `smbdirect_socket_accept()` before granting credits to the peer.

`smbdirect_socket_accept()` waits for a ready socket if needed, detaches it from the listener, sets it connected from the caller's perspective, and invokes `smbdirect_accept_negotiate_finish()` to post receive buffers, grant credits, send the negotiation response, and complete the real connected setup once the send completion succeeds.

## Dependencies
This file depends on `internal.h` for private socket and connection helpers, `pdu.h` for negotiate PDUs, RDMA CM/IB verbs through the socket fields, and `../common/smb2status.h` for `STATUS_SUCCESS` and `STATUS_NOT_SUPPORTED`. It calls connection helpers from `connection.c`, lifecycle helpers from `socket.c`, and listener queues maintained in `listen.c`.

## Integration points
The listener path in `listen.c` calls `smbdirect_accept_connect_request()` after creating an accepting socket. The public accept API returns sockets to the upper SMB transport layer through `smbdirect_socket_accept()`. Once negotiation finishes successfully, `smbdirect_connection_negotiation_done()` initializes refill and immediate-send work and wakes waiters. Cleanup paths delegate to `smbdirect_socket_schedule_cleanup()` so that QP draining, memory pool teardown, and listener queue cleanup remain centralized in `socket.c`.

## Risks
Ordering between RDMA established events and negotiation receive completions is subtle; the file uses `connect.lock` and workqueue deferral to handle drivers that deliver receive completions early. Credit granting is intentionally delayed until userspace or the upper SMB layer accepts the socket; changing that ordering could allow a peer to send data before the accepted socket is owned. The negotiation worker calls `smbdirect_connection_put_recv_io()` before parsing the buffer contents, relying on refill work still being disabled and the buffer not being reused until later. Error paths must respect whether a receive has already been posted to the QP, because after posting it can only be recovered by QP drain and completion cleanup.

## Test/build signals
Important build signals are type compatibility with RDMA CM event handlers, IB CQ completion callbacks, packed PDU fields, and status constants. Runtime validation needs RDMA-capable hardware or emulation covering listener backlog pressure, early receive-before-established ordering, successful accept, unsupported SMB Direct version, malformed credit/size fields, timeout handling, and accepted-socket cleanup before and after `smbdirect_socket_accept()`.
