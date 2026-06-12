# Research: sources/linux/net/vmw_vsock/vmci_transport_notify.c

## Purpose
Implements the VMCI vsock notification strategy that uses explicit control packets for stream read/write readiness. It coordinates peer WAITING_READ, WAITING_WRITE, READ, and WROTE notifications, including optional waiting-notify and flow-control optimizations enabled by `vmci_transport_notify.h`.

## Important APIs/Data Structures
The file exports `vmci_transport_notify_pkt_ops`, a `struct vmci_transport_notify_ops` table consumed by the VMCI transport. Per-socket state is accessed through `PKT_FIELD(vsk, ...)`, which maps into `vmci_trans(vsk)->notify.pkt`. Important state includes `peer_waiting_read`, `peer_waiting_write`, `sent_waiting_read`, `sent_waiting_write`, queue generation counters, and adaptive `write_notify_window` values. Temporary receive/send state is carried in `struct vmci_transport_recv_notify_data` and `struct vmci_transport_send_notify_data`.

## Control Flow
Poll paths test `vsock_stream_has_data()` and `vsock_stream_has_space()`, sending WAITING_READ or WAITING_WRITE packets before blocking. Receive setup updates the minimum notify window, captures qpair indexes before dequeue, detects consume queue wrap after dequeue, and sends READ notifications when peers are blocked on write. Send setup captures produce indexes before enqueue, detects produce queue wrap after enqueue, and sends WROTE notifications when peers are blocked on read. Incoming notify packets are dispatched by type in `vmci_transport_notify_pkt_handle_pkt()`, which wakes readers with `vsock_data_ready()` or writers with `sk_write_space()`.

## Dependencies
Depends on VMCI qpair helpers such as `vmci_qpair_consume_free_space()`, `vmci_qpair_produce_buf_ready()`, `vmci_qpair_get_consume_indexes()`, and `vmci_qpair_get_produce_indexes()`. Notification datagrams are sent through `vmci_transport_send_*()` helpers. Socket state uses `struct sock`, `struct vsock_sock`, VMCI transport-private state, and TCP-style shutdown bits.

## Integration Points
The operations table is selected by VMCI transport negotiation/request handling. It plugs into stream recv/send, poll, socket init/destruct, and notification packet processing. It integrates with the same VMCI packet namespace used by other transport control messages.

## Risks
Notification loss is only retried synchronously up to `VMCI_TRANSPORT_MAX_DGRAM_RESENDS`; comments note no deferred resend work. Queue generation arithmetic assumes socket locking across paired qpair index reads and queue operations. Flow-control tuning is stateful and can delay peer wakeups if `write_notify_window` is mishandled. Compile-time optimization flags produce alternate behavior that must remain protocol-compatible.

## Test/Build Signals
Built as part of the VMCI vsock transport when that transport is enabled. Useful validation signals are stream poll/recv/send tests under full and empty qpairs, peer shutdown during notify resend, wraparound queue index cases, and mixed-version negotiation paths where WAITING notifications may or may not be used.
