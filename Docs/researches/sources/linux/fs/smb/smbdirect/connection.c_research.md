# Research: sources/linux/fs/smb/smbdirect/connection.c

## Purpose
Provides the shared SMB Direct connection machinery used after RDMA setup: QP/CQ/PD creation, send and receive memory pools, connected-state transitions, keepalive/idle work, credit accounting, send batching, receive reassembly, data-transfer PDU validation, and mapping kernel iterators into RDMA scatter-gather entries.

## Important APIs/data structures
- Connection lifecycle helpers: `smbdirect_connection_create_qp()`, `smbdirect_connection_destroy_qp()`, `smbdirect_connection_create_mem_pools()`, `smbdirect_connection_destroy_mem_pools()`, `smbdirect_connection_rdma_established()`, and `smbdirect_connection_negotiation_done()`.
- Public data APIs: `smbdirect_connection_send_iter()`, `smbdirect_connection_send_single_iter()`, `smbdirect_connection_recvmsg()`, `smbdirect_connection_send_batch_flush()`, `smbdirect_connection_wait_for_connected()`, and `smbdirect_connection_is_connected()`.
- `struct smbdirect_send_io`, `struct smbdirect_recv_io`, and `struct smbdirect_send_batch` hold posted work requests, DMA SGEs, sibling sends, and batch-credit state.
- `struct smbdirect_data_transfer` carries per-message credits, flags, data offset, payload length, and remaining fragmented length.
- `struct smbdirect_map_sges` is a local adapter for converting `iov_iter` sources to `ib_sge` arrays.

## Control flow
RDMA establishment calls `smbdirect_connection_rdma_established()`, which replaces the temporary connect/accept event handler with the steady-state disconnect handler. Negotiation completion calls `smbdirect_connection_negotiation_done()`, sets the socket connected if needed, initializes refill and immediate-send work, and wakes waiters.

`smbdirect_connection_create_qp()` computes QP capacities from negotiated send credits, receive credits, responder resources, and RDMA RW contexts, checks device CQE/QP/SGE limits, allocates a protection domain and send/receive CQs, and creates an RC QP. The memory-pool helper creates per-socket send and receive slab caches and preallocates receive buffers.

The send path waits for one batch credit, one local post-send credit, and one remote send credit. It grants any newly available receive credits, allocates a send I/O, DMA maps the SMB Direct data-transfer header and payload iterator pages, fills credit and fragmentation fields, and either chains the send into a batch or posts it immediately. Send completions free all sibling I/Os, return local credits, and wake zero-pending waiters.

The receive path posts DMA-mapped receive buffers up to the current target. Completions validate minimum header length, nonzero requested credits, 8-byte data offset alignment, byte length bounds, and negotiated fragmented-size limits. Credits granted by the peer are added to send credits; requested credits update the receive target. Data-bearing buffers are appended to the reassembly queue and wake readers, while empty buffers are recycled. `smbdirect_connection_recvmsg()` drains the reassembly queue into a destination iterator and synthesizes an RFC1002 length header on reads of the first 4 bytes of a new payload.

Idle work first schedules an empty response-requested message, then disconnects if the keepalive remains pending or sent beyond the timeout. Iterator mapping supports `ITER_BVEC`, `ITER_KVEC`, and `ITER_FOLIOQ`, with cleanup of DMA mappings on partial failure.

## Dependencies
This file depends on private SMB Direct state from `internal.h` and PDU layouts from `pdu.h`. It uses RDMA CM, IB verbs, RDMA RW helper APIs, kernel slab/mempool APIs, wait queues, atomics, workqueues, `iov_iter`, and folio queues.

## Integration points
`accept.c` and `connect.c` call lifecycle and negotiation helpers here. `socket.c` invokes QP, MR, and memory-pool teardown during destruction. `mr.c` and `rw.c` rely on negotiated resource and QP state. Exported send, receive, connected-state, and batch functions form the transport operations used by the upper SMB client/server layers.

## Risks
Credit accounting spans several atomic counters and wait queues; missed increments on error paths can deadlock sends or receives. The reassembly queue intentionally mixes lock-free front reads with locked append/removal and memory barriers, so queue length and data length ordering is sensitive. DMA-mapped iterator pages are not pinned by the SGE mapper; unsupported iterator types are rejected, and callers must ensure source lifetime. Send batching relies on only the final WR being signaled and freeing sibling I/Os from the final completion; unexpected completions on unsignaled siblings trigger disconnect. Keepalive and refill work must be disabled before teardown to avoid requeueing freed resources.

## Test/build signals
Build signals include IB/RDMA API compatibility, `iov_iter` type enum coverage, folio queue availability, exported symbol resolution, and QP capacity calculations against current RDMA headers. Runtime coverage should exercise negotiation completion, QP capacity rejection, fragmented sends and receives, RFC1002 header synthesis, keepalive request/response behavior, send batching with remote invalidation, receive-credit refill, queue teardown with pending buffers, and invalid data-transfer PDUs.
