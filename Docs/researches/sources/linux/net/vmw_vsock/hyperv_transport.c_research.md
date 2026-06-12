# Research: sources/linux/net/vmw_vsock/hyperv_transport.c

## Purpose
`hyperv_transport.c` implements the guest-side Hyper-V transport for AF_VSOCK. It maps vsock ports to Hyper-V service GUIDs, uses VMBus channels as byte streams, and registers a `struct vsock_transport` for guest-to-host communication.

## Important APIs/Data Structures
- `struct hvsock`: per-vsock transport state containing service GUIDs, VMBus channel pointer, receive iterator state, and FIN state.
- `struct vmpipe_proto_header`, `struct hvs_recv_buf`, `struct hvs_send_buf`: Hyper-V socket packet framing around byte payloads.
- `srv_id_template`: GUID template where the first four bytes encode the vsock port.
- `hvs_transport`: the `struct vsock_transport` callback table for core AF_VSOCK operations.
- `hvs_drv`: VMBus driver flagged as `.hvsock = true`, with probe/remove/suspend/resume callbacks.

## Control Flow
Initialization rejects old VMBus protocol versions, registers the VMBus driver, then registers `hvs_transport` as a guest-to-host vsock transport. Connect builds local and remote service GUIDs from local and remote ports and sends a VMBus TL connect request. Incoming VMBus channel offers are handled in `hvs_open_connection()`: it validates the service GUID, finds the bound or connecting vsock socket, creates a child socket for host-initiated connections, opens the VMBus channel with ring sizes derived from socket buffers, stores socket state on the channel, and moves sockets to established/accept state.

Data receive uses VMBus packet iterators and copies payload directly to userspace in `hvs_stream_dequeue()`. Data send copies user data into a page-sized send buffer and submits in-band VMBus packets. A zero-length packet represents FIN. Close paths send FIN, schedule a graceful close timeout when needed, and remove sockets when the channel is rescinded or the timeout expires.

## Dependencies
This file depends on Hyper-V VMBus APIs, `hyperv/hvhdk.h`, AF_VSOCK core helpers, kernel socket wait/wakeup semantics, and `vsock_core_register()`. It does not implement datagrams and returns `-EOPNOTSUPP` or false for datagram callbacks.

## Integration Points
The transport integrates with `af_vsock.c` through the `hvs_transport` callback table: socket init/destruct/release, connect, shutdown, stream enqueue/dequeue, readiness checks, poll notifications, and receive-low-water support. It integrates with Hyper-V through channel offers, rescind callbacks, VMBus packet send/read APIs, and VMBus driver registration.

## Risks
The port-to-GUID mapping is a compatibility contract with Windows hosts; accepting invalid GUIDs would misroute traffic. Channel lifetime is tied to socket references stored in per-channel state, so rescind and close paths must balance references. Receive iterator state around FIN packets is delicate because a zero-length packet changes peer shutdown without data delivery. Ring buffer sizing is constrained by old host versions and physically contiguous allocation limits.

## Test/Build Signals
Build signals include successful `hv_sock.o` compilation with `CONFIG_HYPERV_VSOCKETS` and `HYPERV_VMBUS`. Runtime signals include guest-to-host connect, host-to-guest accept, stream send/receive across MTU-sized boundaries, FIN/shutdown handling, channel rescind cleanup, suspend/resume dummy callback behavior during hibernation, and rejection on unsupported VMBus protocol versions.
