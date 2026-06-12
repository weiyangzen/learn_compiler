# Research: sources/linux/net/vmw_vsock/vmci_transport_notify.h

## Purpose
Defines the notification abstraction used by the VMCI vsock transport. It declares the per-operation callback table and the small per-call data structures used by receive and send paths to track queue state around blocking, dequeue, and enqueue operations.

## Important APIs/Data Structures
`struct vmci_transport_notify_ops` is the central API. It contains callbacks for socket lifetime, poll readiness, notification packet handling, receive and send phase hooks, and negotiation/request processing. `struct vmci_transport_recv_notify_data` records consume/produce indexes plus `notify_on_block`; `struct vmci_transport_send_notify_data` records consume/produce indexes for send-side wrap detection. The header declares `vmci_transport_notify_pkt_ops` and `vmci_transport_notify_pkt_q_state_ops`. It also defines `VSOCK_OPTIMIZATION_WAITING_NOTIFY`, `VSOCK_OPTIMIZATION_FLOW_CONTROL`, and `VMCI_TRANSPORT_MAX_DGRAM_RESENDS`.

## Control Flow
This header does not implement runtime flow, but it defines the callback order expected by VMCI stream logic: initialize socket notification state, perform poll checks, run pre-block/pre-dequeue/post-dequeue hooks for receives, run pre-block/pre-enqueue/post-enqueue hooks for sends, and hand incoming VMCI control packets to `handle_notify_pkt()`.

## Dependencies
Includes Linux VMCI definitions/API headers and `vmci_transport.h`, so users of this header depend on VMCI packet, qpair, and transport-private socket structures. The callback signatures expose `struct sock`, `struct vsock_sock`, `struct vmci_transport_packet`, and `struct sockaddr_vm`.

## Integration Points
Used by both packet-notify implementations in `vmci_transport_notify.c` and `vmci_transport_notify_qstate.c`, and by the broader VMCI transport code that selects one of the operation tables. The compile-time optimization macros affect both notification implementations.

## Risks
The callback contract is implicit: callers must pair init/pre/post hooks correctly and preserve socket locking where implementations expect stable qpair indexes. Changing optimization macros changes wire behavior and state layout expectations. Incorrect callback implementations can cause missed wakeups or excessive notifications.

## Test/Build Signals
Build coverage comes from compiling VMCI vsock transport objects. Behavioral tests should exercise both exported operation tables, notification negotiation, and stream readiness transitions. Header changes should be checked against all `struct vmci_transport_notify_ops` initializers for missing or reordered callbacks.
