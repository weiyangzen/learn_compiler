# Research: sources/linux/net/vmw_vsock/vmci_transport_notify_qstate.c

## Purpose
Provides an alternate VMCI vsock notification implementation that derives readiness notifications from qpair state rather than sending explicit WAITING_READ/WAITING_WRITE packets. It still uses READ and WROTE control packets but relies on queue empty/full transitions and local window tracking.

## Important APIs/Data Structures
The exported object is `vmci_transport_notify_pkt_q_state_ops`. State is stored under `vmci_trans(vsk)->notify.pkt_q_state` through `PKT_FIELD()`. Key fields are `write_notify_window`, `write_notify_min_window`, `peer_waiting_write`, and `peer_waiting_write_detected`. The implementation consumes `struct vmci_transport_recv_notify_data` and `struct vmci_transport_send_notify_data`, but several pre hooks are no-ops for qstate mode.

## Control Flow
Socket init/destruct reset qstate notification fields. Poll-in increases the write window when no data is available; poll-out only reports space. Receive init may raise the minimum notify window and request notification on block. Receive post-dequeue uses a memory barrier, detects whether the queue had been full by comparing new free space to bytes copied, marks the peer as waiting if so, and sends READ notifications. Send post-enqueue uses a memory barrier, detects whether the produce buffer had been empty, and sends WROTE notifications to wake readers. Incoming notify packets only process READ and WROTE types.

## Dependencies
Uses VMCI qpair readiness helpers, `vmci_transport_send_read()`, `vmci_transport_send_wrote()`, `vsock_stream_has_data()`, `vsock_stream_has_space()`, `vsock_data_ready()`, and `sk_write_space()`. It depends on socket locking and barriers to make queue transition observations meaningful.

## Integration Points
The operations table plugs into the same VMCI transport notification contract as `vmci_transport_notify_pkt_ops`, but is labeled "always on control packet based operations." Negotiation/request callbacks set windows to the negotiated consume size.

## Risks
This mode infers peer wait state from queue fullness/emptiness, so races around qpair visibility are higher risk; the code uses `smp_mb()` before state reads. Failure to send READ/WROTE notifications is logged after bounded retries but not rescheduled. The receive post-dequeue path intentionally calls `vsock_data_ready()` after read notification, which could cause unexpected extra wakeups if changed carelessly.

## Test/Build Signals
Builds with VMCI vsock transport. Regression tests should cover transitions from full to non-full queues, empty to non-empty queues, repeated block/unblock cycles, and packet handling for only READ/WROTE types. Lockdep or concurrency testing is valuable around memory-barrier assumptions.
