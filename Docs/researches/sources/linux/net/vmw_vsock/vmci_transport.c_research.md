# Research: sources/linux/net/vmw_vsock/vmci_transport.c

## Purpose
`vmci_transport.c` implements the VMware VMCI transport for AF_VSOCK. It supports VMCI datagrams for SOCK_DGRAM and control messages, VMCI queue pairs for stream data, protocol negotiation for notification behavior, and dynamic registration as host-to-guest or guest-to-host transport depending on VMCI host/guest state.

## Important APIs/Data Structures
- `struct vmci_transport_packet`: VMCI datagram payload used for stream control messages such as request, negotiate, offer, attach, read/write notifications, reset, shutdown, and waiting notifications.
- `struct vmci_transport`: per-socket VMCI state containing datagram handle, queue pair handle, qpair pointer, buffer sizes, detach subscription, notify ops, cleanup list node, socket pointer, and lock.
- `vmci_transport`: the `struct vsock_transport` callback table registered with the AF_VSOCK core.
- Datagram callbacks: `vmci_transport_recv_dgram_cb()` and `vmci_transport_recv_stream_cb()`.
- Handshake handlers: `vmci_transport_recv_listen()`, `vmci_transport_recv_connecting_server()`, `vmci_transport_recv_connecting_client()`, and `vmci_transport_recv_connected()`.
- Exported notification packet helpers declared in `vmci_transport.h`, such as `vmci_transport_send_wrote()` and `vmci_transport_send_waiting_read()`.

## Control Flow
Initialization creates a VMCI datagram handle for stream control packets, subscribes to queue-pair resumed events, registers datagram support with the vsock core, and registers a VMCI callback that later registers host-to-guest or guest-to-host features. Socket init allocates `struct vmci_transport` and initializes invalid handles and locks.

Datagram sockets bind by creating a VMCI datagram receive handle; send allocates a VMCI datagram, copies userspace payload, and sends it to the destination handle; receive dequeues skb-wrapped VMCI datagrams and copies payload plus source address to userspace.

Stream connect sends a `REQUEST2` with supported protocol bits unless an old-protocol override is active. The listener receives requests, creates a pending child, chooses a queue-pair size, negotiates notification protocol, and schedules pending cleanup. The connecting client receives negotiate, allocates a VMCI queue pair, subscribes to peer detach, sends an offer, and waits for attach. The server attaches to the offered queue pair, marks the child established, inserts it into connected lookup, sends attach, and enqueues it for accept. Established sockets move stream data through `vmci_qpair_enquev()` and `vmci_qpair_dequev()` while control packets update shutdown/reset and notification state.

Destruction prevents detach callbacks from seeing a dying socket, delegates notify cleanup, queues transport resources for asynchronous cleanup, and later unsubscribes events, detaches queue pairs, and frees memory.

## Dependencies
This file depends on VMware VMCI datagram, queue-pair, event, and callback APIs; AF_VSOCK core helpers; VMCI notification helper implementations outside this listed subset; and VMCI constants from `vmci_transport.h` and `linux/vmw_vmci_*` headers.

## Integration Points
AF_VSOCK core calls the `vmci_transport` callbacks for init, release, connect, datagram operations, stream enqueue/dequeue/readiness, notifications, shutdown, and local CID lookup. VMCI interrupt/bottom-half callbacks call into AF_VSOCK lookup helpers and schedule process-context work for most packet handling. Notification operations are selected between legacy packet notification and queue-state notification implementations.

## Risks
Handshake state is complex and split across bottom-half callbacks, workqueue processing, pending sockets, and accept queues. Incorrect reference counting around pending cleanup or scheduled receive work can leak or free sockets prematurely. Queue-pair detach events can arrive in varied contexts, so the `trans->lock` and socket locking assumptions are critical. Protocol override and backward compatibility paths can create unusual reset/invalid sequencing. Datagram permission checks enforce trust and global namespace limits; relaxing them would expose host or hypervisor resources.

## Test/Build Signals
Build signals include linking `vmw_vsock_vmci_transport.o` with `vmci_transport_notify.o` and `vmci_transport_notify_qstate.o`, resolving VMCI APIs, and module aliases for `PF_VSOCK`. Runtime signals include VMCI datagram bind/send/recv, stream connect in both host and guest roles, old and new protocol negotiation, queue-pair detach cleanup, VM resume handling, accept backlog refusal, shutdown/reset behavior with unread data, and module unload after active sockets close.
