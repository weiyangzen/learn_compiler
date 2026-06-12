# Research: sources/linux/net/vmw_vsock/virtio_transport_common.c

## Purpose
`virtio_transport_common.c` provides reusable virtio-vsock packet logic shared by virtio, vhost, loopback, and similar transports. It builds and parses virtio-vsock skbs, enforces credit-based flow control, implements stream and seqpacket enqueue/dequeue, handles connection state packets, emits monitor tap packets, and exports common transport callbacks.

## Important APIs/Data Structures
- `struct virtio_vsock_pkt_info`: packet construction input used by send helpers.
- `struct virtio_vsock_sock`: per-socket virtio state referenced through `vsk->trans`, including RX queue, RX/TX locks, buffer allocation, credit counters, bytes unsent, and seqpacket message count.
- Exported send/data APIs: `virtio_transport_connect`, `virtio_transport_shutdown`, `virtio_transport_stream_enqueue`, `virtio_transport_seqpacket_enqueue`, `virtio_transport_stream_dequeue`, `virtio_transport_seqpacket_dequeue`, and `virtio_transport_read_skb`.
- Exported credit APIs: `virtio_transport_get_credit`, `virtio_transport_put_credit`, `virtio_transport_inc_tx_pkt`, `virtio_transport_consume_skb_sent`, and `virtio_transport_notify_set_rcvlowat`.
- Receive dispatcher: `virtio_transport_recv_pkt()`.
- Tap conversion: `virtio_transport_deliver_tap_pkt()` and the internal `virtio_transport_build_skb()`.

## Control Flow
Send flow starts with a core callback such as connect, shutdown, or stream enqueue. `virtio_transport_send_pkt_info()` selects the socket type, finds transport ops, computes source/destination CIDs and ports, reserves available peer credit, optionally prepares MSG_ZEROCOPY state, fragments data into skbs, stamps virtio-vsock headers and local credit state, then calls the concrete transport `send_pkt()` callback. Unsent bytes and credit are adjusted when sends fail or complete.

Receive flow enters `virtio_transport_recv_pkt()` with a validated skb from a concrete transport. It builds source/destination addresses, emits trace data, validates packet type, finds an existing connected socket or bound listener, verifies socket type and transport ownership, updates peer credit fields, then dispatches by TCP-like socket state. Listener packets create child sockets, assign the same transport, enqueue them for accept, and send responses. Connecting sockets accept responses or reset on errors. Established sockets enqueue payload, process credit requests/updates, handle shutdown, or close on reset.

Stream dequeue copies queued skb data to userspace, updates forward counters, and sends credit updates when useful. Seqpacket dequeue preserves message boundaries using `VIRTIO_VSOCK_SEQ_EOM` and `VIRTIO_VSOCK_SEQ_EOR`. Close paths send shutdown/reset as needed, schedule graceful close timeout work, purge RX queues, and remove sockets from core lookup tables.

## Dependencies
This file depends on virtio-vsock UAPI headers, skb and zerocopy helpers, AF_VSOCK core helpers, trace events, and concrete `struct virtio_transport` providers that supply `send_pkt()` and optional zerocopy capacity checks. It also depends on `af_vsock_tap.c` for monitor delivery.

## Integration Points
Guest virtio, vhost, and loopback transports embed a `struct virtio_transport` whose `.transport` callbacks mostly point at this file. AF_VSOCK core uses those callbacks for socket operations. Concrete transports call `virtio_transport_recv_pkt()` on incoming packets and `virtio_transport_consume_skb_sent()` after TX completion. Monitoring integrates through `vsockmon` headers emitted to registered taps.

## Risks
Credit accounting is the highest-risk area: `tx_cnt`, `peer_fwd_cnt`, `buf_alloc`, `buf_used`, `rx_bytes`, and skb overhead must stay consistent or peers can stall or overrun memory. Seqpacket message counting must match EOM flags or receives can block forever or split messages incorrectly. Zerocopy paths must correctly manage ubuf references and skb ownership. The receive dispatcher runs under transport locks and then socket locks, so ordering must stay compatible with AF_VSOCK table locking.

## Test/Build Signals
Build signals include `vmw_vsock_virtio_transport_common.o` exporting all callback symbols used by virtio, vhost, and loopback modules. Runtime signals include stream and seqpacket connect, payload fragmentation, MSG_PEEK, MSG_EOR, credit update behavior under small receive buffers, shutdown/reset state transitions, `SO_RCVLOWAT` wakeups, zerocopy sends, monitor packet capture, and cleanup of queued skbs during socket release.
