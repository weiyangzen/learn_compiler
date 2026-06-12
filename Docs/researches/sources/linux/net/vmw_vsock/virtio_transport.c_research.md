# Research: sources/linux/net/vmw_vsock/virtio_transport.c

## Purpose
`virtio_transport.c` implements the guest virtio-vsock transport. It owns the virtio device instance, virtqueues, workqueue processing, guest CID tracking, and the concrete `send_pkt` operation used by shared virtio-vsock transport logic.

## Important APIs/Data Structures
- `struct virtio_vsock`: per-device state for RX, TX, event virtqueues, locks, work items, queued packet list, guest CID, seqpacket feature state, and scatter-gather buffers.
- `the_virtio_vsock`: global RCU pointer to the single supported guest virtio-vsock device.
- `virtio_transport`: `struct virtio_transport` wrapper embedding the AF_VSOCK `struct vsock_transport` callbacks and virtio-specific `send_pkt`/zerocopy capability methods.
- Virtqueue callbacks: `virtio_vsock_rx_done()`, `virtio_vsock_tx_done()`, and `virtio_vsock_event_done()`.
- Driver table: `virtio_vsock_driver`, `id_table`, and `features`.

## Control Flow
Module initialization creates a per-CPU workqueue, registers the embedded transport as guest-to-host with the AF_VSOCK core, and registers the virtio driver. Probe enforces a single device, allocates and initializes `struct virtio_vsock`, detects seqpacket support, creates RX/TX/event virtqueues, reads the guest CID, publishes the RCU global pointer, fills RX/event queues, and enables worker processing.

Outgoing packets are queued by shared virtio logic through `virtio_transport_send_pkt()`. The fast path can place a skb directly on the TX virtqueue when possible; otherwise packets are queued on `send_pkt_queue` and drained by `virtio_transport_send_pkt_work()`. RX work pulls skbs from the RX virtqueue, validates lengths, appends payload, delivers tap copies, forwards packets to `virtio_transport_recv_pkt()`, and refills RX buffers. Event work handles transport reset and updates the guest CID, resetting connected sockets when the CID changes.

Remove and freeze paths unpublish the device, reset queues, detach unused buffers, purge pending sends, delete virtqueues, flush work, and free device state. Restore recreates virtqueues and republishes the device.

## Dependencies
This file depends on virtio core APIs, virtqueue APIs, `linux/virtio_vsock.h`, DMA-safe event storage, RCU, workqueues, and the shared exported functions in `virtio_transport_common.c`. It depends on `af_vsock.c` for transport registration and connected-socket iteration during reset.

## Integration Points
The embedded `struct vsock_transport` provides callbacks consumed by `af_vsock.c`, most of which delegate to `virtio_transport_common.c`. The virtio driver binds to `VIRTIO_ID_VSOCK` devices and advertises `VIRTIO_VSOCK_F_SEQPACKET`. Packet monitoring integrates via shared tap delivery. Power-management integration uses optional freeze/restore callbacks.

## Risks
Only one guest virtio-vsock device is supported, so probe and restore must maintain the global RCU pointer correctly. Workqueue, virtqueue, and removal ordering are critical to avoid use-after-free. TX reply accounting gates RX processing; mistakes can stall receive. CID reset events must clear connected sockets to avoid traffic continuing with stale addresses. Zerocopy requires valid scatter-gather limits and completion accounting.

## Test/Build Signals
Build signals include `vmw_vsock_virtio_transport.o` linking against exported common virtio-vsock symbols. Runtime signals include virtio device probe/remove, guest CID retrieval, stream connect to host, seqpacket feature negotiation, RX/TX under load, zerocopy send paths when enabled, event reset handling, suspend/resume, and no leaked skbs after virtqueue teardown.
