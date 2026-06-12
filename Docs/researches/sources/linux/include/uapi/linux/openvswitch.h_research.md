# Research: sources/linux/include/uapi/linux/openvswitch.h

## Purpose
This header defines the Open vSwitch kernel datapath Generic Netlink ABI. It covers datapaths, packets, virtual ports, flows, flow keys, tunnel keys, actions, meters, and conntrack limits.

## Important APIs/Data Structures
`struct ovs_header` prefixes OVS Generic Netlink payloads with a datapath ifindex. Families include `ovs_datapath`, `ovs_packet`, `ovs_vport`, `ovs_flow`, `ovs_meter`, and `ovs_ct_limit`. Key structs include `ovs_dp_stats`, `ovs_dp_megaflow_stats`, `ovs_vport_stats`, `ovs_flow_stats`, flow key structs for Ethernet, IPv4, IPv6, TCP, UDP, SCTP, ICMP, ARP, ND, conntrack tuples, NSH, and action structs for VLAN/MPLS/Ethernet/hash/truncation. Enums define command and attribute IDs for datapaths, packets, vports, tunnel options, flow keys, flow attributes, userspace actions, sampling, conntrack/NAT, actions, meters, bands, zone limits, and decrement-TTL handling.

## Control Flow
Userspace creates or modifies datapaths through the datapath family, adds vports through the vport family, installs flows with nested key/mask/action attributes, and receives packet miss or userspace-action upcalls through the packet family. Packet execution sends a packet plus key and action attributes to the kernel. Meter and conntrack-limit families configure rate limiting and per-zone conntrack bounds.

## Dependencies
The header includes `<linux/types.h>` and `<linux/if_ether.h>`. It assumes Generic Netlink nested-attribute encoding and uses big-endian protocol fields for network headers.

## Integration Points
The primary consumer is the Open vSwitch userspace daemon and tooling. The ABI integrates with netlink sockets, Linux network devices, tunnel devices, conntrack, psample, and packet upcall paths.

## Risks
The ABI is large and nested; attribute ordering and exact lengths matter. Comments warn that key attribute IDs 29 and 30 were claimed by userspace and should not be sent to the kernel in some contexts. Several attributes are kernel-only under `__KERNEL__`. Flow masks treat omitted fields as wildcarded, while absent masks imply exact match for all key bits, which is an easy semantic trap. Some action combinations have protocol constraints, such as MPLS ethertypes and NAT attributes requiring conntrack commit context.

## Test/Build Signals
Build signals include successful inclusion with netlink and Ethernet headers. Runtime tests should create a datapath, add vports, install exact and masked flows, verify miss upcalls, execute actions, validate tunnel key attributes, query stats, and test rejection of malformed nested attributes or unsupported action combinations.
