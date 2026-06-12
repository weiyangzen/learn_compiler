# Research: sources/linux/net/openvswitch/flow.c

## Purpose
`flow.c` extracts Open vSwitch flow keys from packets and maintains per-flow statistics. It translates skb headers and metadata into `struct sw_flow_key`, handling Ethernet, L3-only packets, VLANs, IPv4, IPv6, ARP/RARP, MPLS, NSH, conntrack metadata, tunnel metadata, and userspace-provided packet metadata.

## Important APIs/Data Structures
- `ovs_flow_used_time()` converts a flow's last-used jiffies into a millisecond timestamp.
- `ovs_flow_stats_update()`, `ovs_flow_stats_get()`, and `ovs_flow_stats_clear()` maintain per-CPU stats and aggregate them.
- Parser helpers include `check_header()`, `check_iphdr()`, `parse_vlan_tag()`, `parse_vlan()`, `parse_ethertype()`, `parse_ipv6hdr()`, `parse_icmpv6()`, and `parse_nsh()`.
- `key_extract_l3l4()` fills protocol-specific parts of `sw_flow_key`.
- `ovs_flow_key_update_l3l4()` and `ovs_flow_key_update()` refresh key fields after packet mutation.
- `ovs_flow_key_extract()` is the main ingress extractor for packets from vports.
- `ovs_flow_key_extract_userspace()` extracts metadata from netlink attributes before parsing a packet supplied by userspace.

## Control Flow
Ingress starts with tunnel metadata and physical metadata population in `ovs_flow_key_extract()`. The code determines `mac_proto` from the input netdevice type, parses L2 headers through `key_extract()`, then parses L3/L4 headers through `key_extract_l3l4()`. After successful parsing, conntrack fields are filled through `ovs_ct_fill_key()`, with TC skb extension state optionally overriding recirculation and post-conntrack metadata.

## Dependencies
The file depends on Linux skb/header helpers, tunnel metadata, IPv4/IPv6/MPLS/NSH/conntrack headers, and local `conntrack.h`, `datapath.h`, `flow.h`, `flow_netlink.h`, and `vport.h`. It uses `flow_stats_cache`, which is created in `flow_table.c`.

## Integration Points
`vport.c` calls `ovs_flow_key_extract()` before handing packets to datapath processing. `flow_netlink.c` supplies metadata parsing for userspace-injected packets. `flow_table.c` consumes the generated keys for lookup and insertion. Conntrack code fills and validates CT-related key fields.

## Risks
Packet parsing deliberately treats several malformed or truncated protocol headers as zeroed fields rather than fatal errors, so matching semantics depend on those fallback paths. VLAN parsing may mutate skb VLAN state. IPv6 ND fields overlap with conntrack original tuple storage, requiring netlink validation to keep them exclusive. Per-CPU stats allocation can fall back to CPU 0 stats under memory pressure.

## Test/Build Signals
Good coverage includes packet key extraction for Ethernet and L3-only devices, hardware and inline VLAN tags, double VLAN, IPv4 fragments, IPv6 extension headers and fragments, TCP/UDP/SCTP/ICMP/ICMPv6, ND options, ARP/RARP, MPLS depth limits, NSH MD type 1/2 behavior, tunnel options, TC post-CT metadata, and stats aggregation under multi-CPU traffic.
