# Research: sources/linux/include/linux/virtio_vsock.h

## Purpose
This header defines the in-kernel virtio transport interface for AF_VSOCK sockets. It covers skb allocation/layout helpers, per-socket virtio-vsock accounting state, transport callbacks, and exported operations used by virtio/vhost/vsock implementations to enqueue, dequeue, credit, notify, and receive packets.

## Important APIs/data structures
- `struct virtio_vsock_skb_cb` stores skb control flags for reply tracking, tap delivery tracking, and stream offset.
- `struct virtio_vsock_sock` is per-socket transport state hung off `vsock_sock->trans`; it tracks transmit credits, peer forwarding counters, receive buffer usage, queued skbs, and seqpacket message count under `tx_lock` and `rx_lock`.
- `struct virtio_vsock_pkt_info` packages packet construction inputs such as remote CID/port, message, net namespace, type, op, flags, and reply bit.
- `struct virtio_transport` embeds `struct vsock_transport` first and adds `send_pkt()` plus optional `can_msgzerocopy()`.
- skb helpers include `virtio_vsock_hdr()`, `virtio_vsock_alloc_skb()`, queue wrappers, `virtio_vsock_skb_len()`, and tap/reply flag accessors.
- Transport APIs include stream/datagram/seqpacket enqueue/dequeue, connect/shutdown/release/destruct, poll and notify hooks, credit helpers, packet receive, skb purge/read, and receive-low-water notification.

## Control flow
Callers allocate an skb with virtio-vsock headroom, fill or inspect the `virtio_vsock_hdr`, set control flags in `skb->cb`, and queue it on protected skb queues. Socket send paths call `virtio_transport_*_enqueue()` and the concrete transport's `send_pkt()` consumes the skb. Receive paths call `virtio_transport_recv_pkt()`, which routes packets into per-socket state and wake/notify flows. Credit helpers update transmit and receive window accounting so streams and seqpackets can apply flow control.

## Dependencies
The header depends on UAPI virtio-vsock definitions, socket and skb infrastructure, `net/sock.h`, and AF_VSOCK core types. It assumes `struct sk_buff`, `struct sk_buff_head`, `struct vsock_sock`, `struct vsock_transport`, `struct msghdr`, `struct net`, and vsock notify data are provided by included networking headers.

## Integration points
Virtio-vsock device drivers, vhost-vsock, and any alternative virtio-based vsock transport consume this header to bind into AF_VSOCK. The embedded-first `struct vsock_transport` is an ABI-style layout contract with generic vsock code. Packet tap delivery integrates with monitoring paths, and `struct net` parameters connect packet handling to network namespaces.

## Risks
The skb helpers assume enough control-buffer space and correct headroom reservation. Credit fields are split across transmit and receive locks; mixing lock domains risks stale windows or races. The nonlinear skb length path manually sets `skb->len`, so incorrect size calculations can corrupt packet accounting. `send_pkt()` takes ownership of skbs, making double-free or leak bugs likely if callers mishandle errors.

## Test/build signals
Build coverage should include virtio-vsock, vhost-vsock, stream, datagram, seqpacket, and MSG_ZEROCOPY configurations. Runtime signals include vsock connect/send/receive tests across guest-host boundaries, credit exhaustion/recovery, skb queue purging on close, and tap delivery behavior.
