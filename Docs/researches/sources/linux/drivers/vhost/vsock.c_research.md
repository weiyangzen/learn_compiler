# Research: sources/linux/drivers/vhost/vsock.c

## Purpose
This file implements the vhost transport for AF_VSOCK, exposing `/dev/vhost-vsock` so a userspace VMM can connect guest virtio-vsock queues to the host kernel vsock stack. It handles CID registration, feature negotiation, virtqueue TX/RX processing, queued host-to-guest packets, and misc-device file operations.

## Important APIs and Data Structures
`struct vhost_vsock` embeds `struct vhost_dev`, two `struct vhost_virtqueue` entries, a network namespace reference, an RCU hash node keyed by guest CID, `send_pkt_work`, an skb queue, reply backpressure counter, guest CID, and seqpacket capability state. Important routines include `vhost_transport_send_pkt`, `vhost_transport_cancel_pkt`, `vhost_vsock_alloc_skb`, `vhost_vsock_handle_tx_kick`, `vhost_vsock_handle_rx_kick`, `vhost_vsock_start`, `vhost_vsock_stop`, `vhost_vsock_set_cid`, `vhost_vsock_set_features`, and `vhost_vsock_dev_ioctl`.

## Control Flow
Open allocates a `vhost_vsock`, initializes two virtqueues, records the current network namespace, and calls `vhost_dev_init`. Userspace sets a guest CID, ring parameters, features, and running state via ioctls. Guest-to-host traffic is pulled from the TX virtqueue, copied into skbs, address-checked against the guest CID and host CID, delivered to `virtio_transport_recv_pkt`, and the descriptor is marked used. Host-to-guest traffic is enqueued by the virtio transport, scheduled onto RX work, copied into guest-provided buffers, possibly split across buffers, and completed with signals. Release removes the CID from the global hash, waits for RCU readers, resets orphaned sockets, stops queues, flushes work, purges skbs, and cleans up vhost state.

## Dependencies
The implementation depends on vhost core APIs from `vhost.h`, AF_VSOCK and virtio-vsock transport helpers, skbuff queues, hashtable/RCU, miscdevice registration, copy-to/from-iter, net namespace tracking, and vhost IOTLB feature support.

## Integration Points
The static `virtio_transport vhost_transport` registers as `VSOCK_TRANSPORT_F_H2G`. File operations delegate generic read/write/poll to vhost core. Feature negotiation exposes common vhost features, `VIRTIO_F_ACCESS_PLATFORM`, `VIRTIO_VSOCK_F_SEQPACKET`, and backend `VHOST_BACKEND_F_IOTLB_MSG_V2`.

## Risks
CID uniqueness and namespace matching are RCU-protected and must remain correct to avoid cross-VM routing. TX processing uses `queued_replies` to avoid reply exhaustion; mistakes can starve TX or overrun reply resources. Packet splitting must preserve seqpacket EOM/EOR only on the final fragment. Release must coordinate hash removal, orphan reset, queue stop, and skb purge without races.

## Test and Build Signals
Build requires vhost-vsock and virtio-vsock symbols. Useful tests include VMM ioctl setup, CID collision rejection, stream and seqpacket traffic, large-packet fragmentation, IOTLB feature negotiation, nonblocking char-device poll/read/write paths, netns isolation, and release while sockets are connected.
