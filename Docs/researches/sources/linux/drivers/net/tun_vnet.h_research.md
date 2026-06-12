# Research: sources/linux/drivers/net/tun_vnet.h

## Purpose
`tun_vnet.h` centralizes TUN/TAP virtio-net header handling. It parses and emits virtio-net headers for userspace packet I/O, handles legacy and explicit endian selection, supports optional tunnel offload header sizing, and converts between skb offload metadata and virtio header fields.

## Important APIs/Data Structures
- `TUN_VNET_LE` and `TUN_VNET_BE` reserve high bits in the tun flag word for virtual header endian selection.
- `TUN_VNET_TNL_SIZE` is the tunnel-aware virtio header size, `sizeof(struct virtio_net_hdr_v1_hash_tunnel)`.
- `tun_vnet_ioctl()` implements `TUNGETVNETHDRSZ`, `TUNSETVNETHDRSZ`, `TUNGETVNETLE`, `TUNSETVNETLE`, `TUNGETVNETBE`, and `TUNSETVNETBE`.
- `__tun_vnet_hdr_get()` and `__tun_vnet_hdr_put()` are the main iov iterator parsers/emitters, with wrappers for non-tunnel features.
- `tun_vnet_hdr_to_skb()`, `tun_vnet_hdr_tnl_to_skb()`, `tun_vnet_hdr_from_skb()`, and `tun_vnet_hdr_tnl_from_skb()` bridge virtio header metadata to and from skb GSO/checksum state.
- `tun_vnet_hdr_guest_features()` infers guest tunnel offload support from configured header size.

## Control Flow
When userspace writes packets to a TUN/TAP file with `IFF_VNET_HDR`, `tun.c` calls `__tun_vnet_hdr_get()`. The helper verifies the iterator has the configured size, copies only the parsed header portion, adjusts `hdr_len` for checksum-needed packets, rejects impossible header lengths, and skips any unused padding between parsed and configured header sizes.

When packets are read back to userspace, `tun.c` calls `__tun_vnet_hdr_put()` after converting skb state to a virtio header. The helper checks space, copies the parsed header size, and zero-fills remaining configured header padding.

Endian helpers choose little endian if `TUN_VNET_LE` is set or if legacy virtio says little endian, unless cross-endian big-endian support is configured and requested. Tunnel offload helpers enable the larger header only when `NETIF_F_GSO_UDP_TUNNEL` is in the active feature set or inferred from the userspace header size.

## Dependencies
This header depends on virtio-net conversion helpers, iov iterators, skb and netdevice feature bits, VLAN tag metadata, `CONFIG_TUN_VNET_CROSS_LE`, and UAPI TUN ioctl constants. It is included directly by `tun.c` and assumes the caller supplies a valid tun flag word, configured vnet header size, iterator, and skb/device context.

## Integration Points
The only direct consumer in this work item is `tun.c`. The ioctl helper is delegated from the tun character ioctl default branch. RX into the kernel uses `__tun_vnet_hdr_get()` plus `tun_vnet_hdr_tnl_to_skb()`. TX to userspace uses `tun_vnet_hdr_tnl_from_skb()` plus `__tun_vnet_hdr_put()`. XDP-to-skb paths also use the tunnel-aware parser when converting external XDP buffers.

## Risks
Header size and endian mistakes can corrupt offload metadata in ways that surface as checksum or GSO failures. The helper intentionally accepts configured sizes larger than parsed sizes, so iterator advancement and zero padding must remain exact. `hdr_len` validation depends on the iterator count after header extraction, so off-by-one changes can admit truncated packets or reject valid ones. Tunnel offload inference from header size is heuristic because tun does not know negotiated guest features.

## Test/Build Signals
Build signals include successful compilation with and without `CONFIG_TUN_VNET_CROSS_LE` and with current virtio-net structure definitions. Runtime tests should cover `TUNSETVNETHDRSZ`, endian ioctls, checksum-needed packets, GSO packets, too-small headers, tunnel GSO headers, and reads/writes where configured header size is larger than the parsed structure.
