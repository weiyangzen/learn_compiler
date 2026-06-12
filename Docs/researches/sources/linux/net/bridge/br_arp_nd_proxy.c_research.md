# Research: sources/linux/net/bridge/br_arp_nd_proxy.c

## Purpose
`br_arp_nd_proxy.c` implements bridge ARP proxy/suppression and IPv6 Neighbor Discovery suppression. It prevents unnecessary flooding to neighbor-suppressed ports and, when safe, synthesizes ARP replies or Neighbor Advertisements using the bridge neighbor and FDB tables.

## Important APIs and Data Structures
`br_recalculate_neigh_suppress_enabled()` scans bridge ports and toggles the bridge-level `BROPT_NEIGH_SUPPRESS_ENABLED` optimization bit.

For IPv4, `br_do_proxy_suppress_arp()` parses ARP/RARP packets, checks local addresses and neighbor cache entries, looks up matching FDB entries, optionally sends a proxy ARP reply through `br_arp_send()`, and sets `BR_INPUT_SKB_CB(skb)->proxyarp_replied`.

For IPv6, `br_is_nd_neigh_msg()` identifies Neighbor Solicitation/Advertisement ICMPv6 messages, and `br_do_suppress_nd()` performs analogous suppression/proxy behavior using `nd_tbl` and `br_nd_send()`.

`br_is_neigh_suppress_enabled()` resolves whether suppression applies globally on a port or per VLAN through `BR_NEIGH_SUPPRESS`, `BR_NEIGH_VLAN_SUPPRESS`, and VLAN private flags.

## Control Flow
Bridge ingress/transmit paths call the ARP or ND helpers only when the bridge-level suppression option is enabled and the packet type matches. The helpers clear the `proxyarp_replied` marker, validate packet shape, reject local/multicast/loopback or irrelevant operations, and return early when suppression should not apply.

For ARP requests, the code optionally maps the VLAN ID to a VLAN device, avoids proxying local bridge IP addresses, checks the ARP neighbor table for a valid entry, then checks whether that neighbor MAC is present in the bridge FDB. If the source port or destination port policy allows proxying/suppression, it sends an ARP reply and marks the skb as replied/suppressed.

For ND, the code rejects non-solicitation cases except for special flood-suppression markers, validates IPv6 source/destination semantics, maps VLAN devices, avoids replying for local IPs, looks up valid ND neighbors and FDB destinations, sends an NA when the destination port is suppressed, and marks the skb accordingly.

## Dependencies
The file depends on bridge private structures, bridge VLAN helpers, FDB lookup, sk_buff bridge control block fields, Linux ARP and neighbor tables, IPv4 address helpers, IPv6 address/configuration and checksum helpers, VLAN device lookup, and RCU-protected device/neighbor access.

IPv4 portions are compiled under `CONFIG_INET`; IPv6 portions are compiled under `CONFIG_IPV6`.

## Integration Points
`br_dev_xmit()` and bridge ingress paths use these helpers before flooding or forwarding packets. VLAN-aware bridges rely on `br_is_neigh_suppress_enabled()` to decide per-VID behavior. The output path uses normal kernel receive/transmit functions: `arp_xmit()`, `dev_queue_xmit()`, or `netif_rx()` depending on whether the packet is being emitted on a port or injected locally.

The `proxyarp_replied` marker is consumed by bridge forwarding logic to avoid forwarding packets to ports where suppression/proxy response already handled the neighbor query.

## Risks
Packet parsing is security-sensitive because ARP and ND packets can be malformed or truncated. VLAN tag/PVID handling must preserve on-wire behavior when synthesizing replies. Incorrect local-address checks could proxy the bridge's own IPs or suppress traffic that should be delivered locally.

The code combines neighbor cache state with bridge FDB state; stale or invalid entries can lead to missing replies or unnecessary flooding. RCU assumptions matter for port, VLAN, and FDB lookups.

## Test and Build Signals
Validation should cover ARP proxy, ARP suppression, IPv6 NS/NA suppression, VLAN-tagged and PVID cases, local bridge/VLAN IP addresses, unknown or stale neighbors, proxyarp/proxyarp_wifi flags, per-VLAN suppression flags, and IPv4/IPv6-disabled builds. Packet captures should confirm correct source/destination MACs, VLAN tags, checksums, and flood suppression behavior.
