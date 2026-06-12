# Research: sources/linux/drivers/infiniband/hw/erdma/erdma_cm.c

## Purpose
This file implements ERDMA iWARP connection management over TCP and MPA. It manages connection endpoint (`erdma_cep`) lifetimes, socket callback interception, active connects, passive listeners, MPA request/reply parsing, accept/reject flows, timeout handling, IWCM upcalls, and cleanup on peer or local close.

## Important APIs/Data Structures
- Global `erdma_cm_wq` is the single-threaded CM workqueue.
- `struct erdma_cep` instances hold socket, QP, IWCM ID, MPA state, private data, timers, reference count, and listen relationships.
- Work types include accept, read MPA header, close, peer close, MPA timeout, connected, and connect timeout.
- Public IWCM hooks include `erdma_connect()`, `erdma_accept()`, `erdma_reject()`, `erdma_create_listen()`, and `erdma_destroy_listen()`.
- Module-level lifecycle functions are `erdma_cm_init()` and `erdma_cm_exit()`.

## Control Flow
For active connect, `erdma_connect()` validates private data, ORD/IRD, IPv4 addresses, and QP existence, creates a TCP socket, allocates a CEP, associates CEP/QP/IWCM ID/socket, installs socket callbacks, starts nonblocking connect, and queues either connected work or a connect timeout. When TCP reaches established state, connected work sends an MPA request with ERDMA extension data and waits for an MPA reply. Reply processing validates key, reject bit, marker/CRC flags, private data, and negotiated CC, then modifies the QP to RTS and reports `IW_CM_EVENT_CONNECT_REPLY`.

For passive listen, `erdma_create_listen()` creates and binds a TCP socket, allocates a listening CEP, installs callbacks, allocates work items according to backlog, starts listening, and stores the CEP in `id->provider_data`. New TCP connections allocate child CEPs, accept sockets, wait for MPA requests, and report `IW_CM_EVENT_CONNECT_REQUEST`. `erdma_accept()` binds the child CEP to a QP, modifies the QP to RTS, sends MPA reply, and reports established; `erdma_reject()` sends a reject reply and closes.

Socket callbacks queue CM work based on data readiness, TCP established, and close states. The worker serializes each CEP with `in_use`, updates CEP/QP/socket/IWCM references, cancels timers, and releases resources on terminal paths.

## Dependencies
- Depends on Linux sockets, TCP state, workqueues, waitqueues, krefs, and sock callback locking.
- Depends on RDMA IWCM event APIs and address structures.
- Depends on `erdma_qp.c` state transition helpers and QP reference helpers.
- Depends on device attributes from `erdma_main.c`, especially max ORD/IRD and congestion control.

## Integration Points
- Registered into RDMA core for iWARP devices through `erdma_device_ops_iwarp` in `erdma_main.c`.
- QP transitions to RTS/error/closing are delegated to `erdma_modify_qp_state_iwarp()`.
- QP close events call back into `erdma_qp_cm_drop()` to notify IWCM and close sockets.
- Device-level CEP list is anchored in `erdma_dev.cep_list`.

## Risks
- Socket callback replacement/restoration must be exact; stale `sk_user_data` or callbacks can corrupt networking state after teardown.
- CEP lifetime is complex because references come from sockets, IWCM IDs, QPs, work items, listeners, and timers.
- Only IPv4 is accepted; callers using IPv6 receive `-EAFNOSUPPORT`.
- MPA parsing intentionally rejects marker/CRC and protocol violations; partial reads and private-data overrun handling are security-sensitive.
- Workqueue serialization is per CEP but callbacks can race with application close and QP close paths.

## Test/Build Signals
- Build signal requires IWCM and socket APIs from the configured kernel.
- Runtime validation includes active iWARP connect, passive listen/accept, reject, private-data exchange, timeout paths, peer close, and QP close/drop tests.
- Failure signals appear as IWCM connect reply errors, `-EPROTO`, `-ECONNRESET`, `-ETIMEDOUT`, and aborted CEP cleanup paths.
