# Research: sources/linux/include/linux/virtio_net.h

## Purpose
Implements inline helpers for translating between virtio-net headers and Linux SKB metadata. It handles protocol matching, GSO metadata, checksum offload, tunnel header lengths, and receive-side validation.

## Important APIs/Data Structures
Important helpers include `virtio_net_hdr_match_proto`, `virtio_net_hdr_set_proto`, `__virtio_net_hdr_to_skb`, `virtio_net_hdr_to_skb`, `__virtio_net_set_hdrlen`, `__virtio_net_set_tnl_hdrlen`, `virtio_net_hdr_from_skb`, `virtio_l3min`, and checksum/offload handling helpers. It consumes UAPI `virtio_net_hdr` structures and SKB network metadata.

## Control Flow
On receive, a driver copies or maps a virtio-net header, validates protocol and GSO/checksum fields, sets SKB protocol, checksum state, and segmentation metadata, then passes the packet up the network stack. On transmit, it derives a virtio-net header from SKB offload state before queueing to the device.

## Dependencies
Includes VLAN, IPv4, IPv6, UDP, TCP uapi, and virtio-net uapi headers. It depends on SKB helpers, checksum/GSO conventions, and network protocol header layouts supplied through included networking headers.

## Integration Points
Used by virtio-net, vhost-net-like paths, and drivers that exchange virtio-net headers with devices or userspace backends.

## Risks
Header length and checksum offsets are attacker-influenced on receive and must be validated before SKB metadata is trusted. Tunnel and UDP fragmentation offload paths are subtle. Mismatched protocol and GSO type handling can produce bad segmentation or checksum state.

## Test/Build Signals
Build signals are virtio-net and networking stack compilation. Runtime tests should cover RX/TX checksum offload, TSO/UFO/GSO variants, IPv4/IPv6, VLAN, tunnels, malformed headers, short packets, and no-offload fallback.
