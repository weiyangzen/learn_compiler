# Research: sources/linux/fs/smb/smbdirect/connect.c

## Purpose
Implements the client-side SMB Direct connection sequence. It drives RDMA address resolution, route resolution, RDMA connect, SMB Direct negotiation request transmission, negotiation response validation, memory registration pool creation, and the synchronous connect wrapper used by callers that want to block until connected.

## Important APIs/data structures
- `smbdirect_connect()` starts asynchronous connection setup for a socket and destination address.
- `smbdirect_connect_sync()` calls `smbdirect_connect()` and waits for `SMBDIRECT_SOCKET_CONNECTED`.
- `smbdirect_connect_rdma_event_handler()` is the RDMA CM state machine for address, route, and established events before the steady connected handler takes over.
- `smbdirect_connect_negotiate_start()` constructs and sends `struct smbdirect_negotiate_req` and posts a receive for `struct smbdirect_negotiate_resp`.
- The main state is `struct smbdirect_socket`, especially `status`, `rdma.expected_event`, `ib.dev`, `parameters`, send/receive credits, MR settings, and idle timer state.

## Control flow
`smbdirect_connect()` verifies the socket is created and error-free, logs source and destination addresses, installs the connect event handler, transitions to `SMBDIRECT_SOCKET_RESOLVE_ADDR_NEEDED`, then calls `rdma_resolve_addr()`.

`smbdirect_connect_rdma_event_handler()` advances the RDMA CM sequence. `RDMA_CM_EVENT_ADDR_RESOLVED` transitions to route resolution. `RDMA_CM_EVENT_ROUTE_RESOLVED` selects the device, verifies FRWR and requested IB/iWARP policy, clamps FRMR and RDMA responder resources, creates the QP, prepares any iWARP IRD/ORD private data, and calls `rdma_connect_locked()`. `RDMA_CM_EVENT_ESTABLISHED` installs the connected RDMA event handler, normalizes peer RDMA resource reporting differences between iWARP and non-iWARP devices, and starts SMB Direct negotiation.

`smbdirect_connect_negotiate_start()` creates memory pools, initializes batch and local send credits, allocates one receive and one send I/O object, fills the negotiate request with local version, requested send credits, and size limits, DMA maps it, posts the negotiation response receive, posts the send, and starts the negotiation timeout.

`smbdirect_connect_negotiate_recv_done()` stores a complete response in the reassembly queue and queues `smbdirect_connect_negotiate_recv_work()`. The worker validates negotiated version, NT status, credit fields, minimum sizes, and preferred send size. It then updates local send/receive/fragmented/RDMA read-write limits, creates the MR list, switches receive buffers to data-transfer completions, refills receives, and calls `smbdirect_connection_negotiation_done()`.

## Dependencies
The file depends on `internal.h` for private connection and cleanup helpers, `pdu.h` for negotiation wire formats, `socket.h` state/status definitions through `internal.h`, and `../common/smb2status.h` for NT status constants. It uses RDMA CM APIs (`rdma_resolve_addr`, `rdma_resolve_route`, `rdma_connect_locked`) and IB DMA mapping APIs.

## Integration points
`socket.c` creates the RDMA CM ID and owns cleanup and destruction. `connection.c` provides QP creation, resource negotiation, memory pools, receive posting, MR list creation, and final connected transition. `mr.c` depends on the MR type and depth selected here. The exported `smbdirect_connect()` and `smbdirect_connect_sync()` are the client-facing entry points consumed by the upper SMB transport layer.

## Risks
The RDMA CM state machine relies on strict `status` and `expected_event` transitions; missed cleanup after a direct RDMA API failure could leave the socket in a running state until the caller schedules cleanup. iWARP resource negotiation has special byte-order and perspective handling, so regressions can break interoperability with legacy or mixed-mode peers. Negotiation response validation updates multiple limits that later bound send fragmentation, receive buffers, and MR depth; accepting an inconsistent combination can cause later data path errors. The receive buffer is returned to the free list before response parsing, relying on refill not reusing it until parsing completes.

## Test/build signals
Build signals include RDMA CM handler prototypes, packed PDU accesses, IB DMA mapping calls, and exported symbol availability. Runtime tests should cover async and sync connect, address/route failure, RDMA rejected/device removal events, iWARP private-data negotiation, invalid negotiation responses, zero credits, small receive/fragmented sizes, MR list creation failure, and timeout cleanup during connect or negotiation.
