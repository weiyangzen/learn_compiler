# Research: sources/linux/net/core/gso.c

## Purpose
`gso.c` implements core Generic Segmentation Offload dispatch and size validation helpers. It routes skbs to registered protocol segmentation handlers, prepares checksum and GSO control-block state, handles GSO partial feature negotiation, and answers whether eventual segments fit network or MAC length constraints.

## Important APIs/Data Structures
Exported APIs are `skb_eth_gso_segment()`, `skb_mac_gso_segment()`, `__skb_gso_segment()`, `skb_gso_validate_network_len()`, and `skb_gso_validate_mac_len()`. The code depends on `struct packet_offload` callbacks registered in `net_hotdata.offload_base`, `struct sk_buff`, `struct skb_shared_info`, `SKB_GSO_CB()`, and feature flags such as `NETIF_F_GSO_PARTIAL`, `NETIF_F_GSO_ROBUST`, and device `gso_partial_features`.

Internal helpers include `skb_needs_check()`, `skb_gso_transport_seglen()`, `skb_gso_network_seglen()`, `skb_gso_mac_seglen()`, and `skb_gso_size_check()`.

## Control Flow
`skb_eth_gso_segment()` scans the RCU-protected offload list for a matching Ethernet protocol and calls its `gso_segment()` callback. `skb_mac_gso_segment()` first determines the network protocol and VLAN depth with `skb_network_protocol()`, pulls the MAC/VLAN header area, dispatches to the matching handler, then restores the skb data pointer.

`__skb_gso_segment()` ensures checksum fields are writable when software checksum completion is needed, prunes `NETIF_F_GSO_PARTIAL` unless the skb is acceptable with the device's partial features, initializes GSO callback metadata, resets MAC header and length, and invokes `skb_mac_gso_segment()`. If segmentation succeeded but the original skb still looks like it needed checksum help, it warns about bad offload.

The validation helpers calculate per-segment transport, network, or MAC lengths, then compare them to the provided MTU/length. `GSO_BY_FRAGS` receives special handling: the helper walks each frag-list skb and checks header size plus each fragment head length.

## Dependencies
The file depends on skb header manipulation, SCTP/TCP/UDP header sizes, GRO/offload registration, netdevice feature flags, checksum state, VLAN protocol discovery, and RCU. It shares the `net_hotdata.offload_base` registry with GRO.

## Integration Points
Transmit paths and virtual switching paths call `__skb_gso_segment()` to split large skbs before devices or lower layers that cannot handle the original GSO frame. Protocol modules supply the actual segmentation callbacks through `packet_offload`. MTU and driver sanity checks use the validation helpers before forwarding or transmitting GSO skbs.

## Risks
Header pull/push balance in `skb_mac_gso_segment()` must remain exact or subsequent layers see corrupted skb pointers. Feature pruning for partial GSO depends on both requested features and device support; an overly permissive check can hand unsupported frames to hardware. Length validation must distinguish transport, network, and MAC scopes correctly. `GSO_BY_FRAGS` logic assumes frag-list layout matches the advertised GSO mode.

## Test/Build Signals
Compile-time protection verifies GSO callback data fits in `skb->cb`. Runtime validation should include segmentation for multiple protocols, VLAN-tagged frames, checksum-none versus checksum-partial paths, GSO partial feature combinations, rx-path callers with `tx_path=false`, `GSO_BY_FRAGS` size checks, and error propagation from protocol handlers.
