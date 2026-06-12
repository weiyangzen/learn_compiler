# Research: sources/linux/include/net/vxlan.h

## Purpose
This header defines VXLAN, VXLAN-GBP, VXLAN-GPE, remote checksum offload, VNI, device, FDB, metadata, and feature helpers used by the Linux VXLAN implementation and offload users.

## Important APIs/Data Structures
- `struct vxlanhdr`, `struct vxlanhdr_gbp`, and `struct vxlanhdr_gpe` model wire headers.
- VNI and flag macros define IANA ports, VNI masks, used bits, GBP policy bits, GPE next-protocol bits, and remote checksum encoding.
- `union vxlan_addr`, `struct vxlan_rdst`, `struct vxlan_config`, `struct vxlan_metadata`, `struct vxlan_sock`, and `struct vxlan_dev` describe tunnel endpoints, configuration, socket state, per-VNI data, stats, and bridge/FDB linkage.
- Inline helpers cover feature checks, headroom, VNI field encode/decode, RCO offsets, address classification, VXLAN netdev detection, FDB offload stubs, nexthop path selection, and GBP header construction.

## Control Flow
VXLAN device creation consumes `vxlan_config`, opens UDP tunnel sockets, hashes devices by VNI, learns or looks up remote destinations, builds VXLAN headers from metadata, and transmits through UDP tunnel helpers. Receive paths decode VNI/GBP/GPE flags, validate allowed bits, update per-VNI stats, and bridge packets to local devices or FDB targets.

## Dependencies
The header depends on UDP tunnel APIs, netdevice, rhashtable/list primitives, IPv6 conditionals, bridge/FDB/switchdev integration, nexthop objects, per-CPU u64 stats, skb GSO feature checks, and endian-safe bit operations.

## Integration Points
It integrates with VXLAN netdevice setup, UDP tunnel offload notification, switchdev FDB replay/offload, bridge multicast database support, metadata-destination collect mode, GBP/GPE users, and NIC feature validation.

## Risks
VXLAN has multiple header variants sharing the same base bytes; wrong flag validation can accept invalid combinations or misinterpret metadata. VNI is only 24 bits and stored shifted in big-endian fields. Remote checksum offload encoding depends on start/offset bounds. Feature checks must strip unsupported encapsulation offloads to avoid bad packets.

## Test/Build Signals
Build should cover IPv6 on/off and switchdev on/off. Runtime tests should cover VNI encode/decode, GBP and GPE receive validation, collect metadata mode, FDB learn/replay/offload clearing, multicast remotes, checksum offload and GSO feature checks, and IPv4/IPv6 VXLAN sockets.
