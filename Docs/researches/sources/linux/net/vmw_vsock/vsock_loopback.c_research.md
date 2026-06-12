# Research: sources/linux/net/vmw_vsock/vsock_loopback.c

## Purpose
Implements the local loopback vsock transport using virtio-vsock common APIs. It provides PF_VSOCK communication to `VMADDR_CID_LOCAL` without a hypervisor transport.

## Important APIs/Data Structures
`struct vsock_loopback` owns a workqueue, packet queue, and work item. `the_vsock_loopback` is the singleton instance. `loopback_transport` is a `struct virtio_transport` whose embedded `transport` table maps most vsock operations to `virtio_transport_*` helpers while supplying loopback-specific send, cancel, local CID, stream allow, seqpacket allow, and zerocopy allow functions.

## Control Flow
`vsock_loopback_send_pkt()` queues outgoing skbs and schedules `vsock_loopback_work()`. The worker splices the queue into a local list under the skb queue lock, then for each skb decrements unsent accounting, delivers tap visibility, and feeds the packet back into `virtio_transport_recv_pkt()` using the loopback transport. Init allocates the workqueue, initializes the queue/work, and registers the transport as `VSOCK_TRANSPORT_F_LOCAL`. Exit unregisters the transport, flushes work, purges queued skbs, and destroys the workqueue.

## Dependencies
Depends on `linux/virtio_vsock.h`, virtio transport common helpers, sk_buff queues, module init/exit infrastructure, and vsock core registration APIs.

## Integration Points
Registered as the local vsock transport and advertised through `MODULE_ALIAS_NETPROTO(PF_VSOCK)`. It reuses virtio transport notification, stream, datagram, seqpacket, zerocopy, and skb read helpers. Seqpacket is allowed only under `vsock_net_mode_global(vsk)`.

## Risks
The singleton queue must be drained safely during module exit; unregister precedes flush/purge to stop new use. `vsock_loopback_stream_allow()` and `msgzerocopy_allow()` currently accept all cases, so policy depends on upper layers. Packets are freed by the receiver after `virtio_transport_consume_skb_sent(skb, false)`.

## Test/Build Signals
Built as a vsock loopback module. Useful tests include stream, seqpacket, datagram, cancellation with queued skbs, module unload while packets are queued, and local CID routing to `VMADDR_CID_LOCAL`.
