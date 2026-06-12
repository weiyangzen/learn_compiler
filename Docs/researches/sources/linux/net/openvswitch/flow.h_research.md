# Research: sources/linux/net/openvswitch/flow.h

## Purpose
`flow.h` defines the canonical Open vSwitch kernel datapath flow key, flow identity, masks, actions, and per-flow statistics. It is the shared contract between packet parsing, netlink flow programming, lookup tables, datapath execution, conntrack metadata, and vport receive paths.

## Important APIs/Data Structures
`struct sw_flow_key` is the central match key. It includes tunnel metadata, physical metadata, MAC protocol, datapath hash, recirculation ID, Ethernet/VLAN fields, conntrack fields, IPv4/IPv6/ARP/MPLS/NSH unions, transport ports, TCP flags, and original conntrack tuples.

`struct sw_flow_mask` stores a masked-key template plus a byte range for optimized comparisons. `struct sw_flow_match` couples a key, optional mask, and active ranges during netlink parsing. `struct sw_flow_id` stores either a UFID or a pointer to an unmasked key. `struct sw_flow` joins hash nodes, key, identity, mask, actions, CPU stats, and CPU usage mask.

Inline helpers identify ND keys, MAC protocol, key-vs-UFID identity, and MAC header lengths.

Public APIs include stats update/get/clear, used-time conversion, packet key extraction, L3/L4 key refresh, and userspace-key extraction.

## Control Flow
Receive paths allocate or stack-allocate an `sw_flow_key`, populate metadata and headers through `ovs_flow_key_extract()`, then pass the key to lookup and execution. Netlink paths initialize `sw_flow_match`, parse attributes into `sw_flow_key` and `sw_flow_mask`, and install `struct sw_flow` entries in `flow_table.c`.

## Dependencies
The header pulls in kernel networking types for Ethernet, IPv6, tunnels, metadata destinations, NSH, jiffies, RCU, cpumasks, and Open vSwitch UAPI structures. It is intentionally broad because many OVS subsystems share the same key layout.

## Integration Points
`flow.c` fills runtime keys from packets. `flow_netlink.c` maps keys and masks to/from netlink attributes and actions. `flow_table.c` hashes and compares keys. `vport.c` invokes packet extraction on ingress. `meter.c` receives keys during meter execution even though current metering mostly uses packet length and meter ID.

## Risks
The `sw_flow_key` layout is performance-sensitive and comparison-sensitive. Alignment and padding matter because masks and comparisons operate on `long` chunks. Overlapping union fields, especially IPv6 ND and conntrack original tuple data, require strict validation so incompatible metadata is not stored in the same bytes. Any new key field must update netlink size estimates, parsing, mask ranges, serialization, and table hashing expectations.

## Test/Build Signals
Compile-time checks in `flow_table.c` validate `struct sw_flow_key` alignment and size. Build failures in netlink or table code often indicate key layout drift. Runtime signals include correct flow install/dump output, packet classification across IPv4, IPv6, VLAN, MPLS, NSH, tunnel, and conntrack cases, and stable per-flow stats under multi-CPU traffic.
