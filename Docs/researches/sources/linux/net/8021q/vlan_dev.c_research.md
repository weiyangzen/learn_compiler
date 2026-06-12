# Research: sources/linux/net/8021q/vlan_dev.c

## Purpose
This file implements the VLAN netdevice operations: transmit, header creation, open/stop, MTU and MAC handling, QoS maps, feature inheritance, statistics, and optional offload pass-through.

## Important APIs/data structures
- `vlan_netdev_ops` is the netdevice operation table installed on VLAN devices.
- `vlan_header_ops` and `vlan_passthru_header_ops` build headers with or without software VLAN header insertion.
- `vlan_dev_hard_start_xmit()` applies hardware-accelerated tags and queues packets to the real device.
- `vlan_dev_set_ingress_priority()` and `vlan_dev_set_egress_priority()` maintain QoS maps.
- `vlan_setup()` applies base Ethernet setup and VLAN-specific flags.
- Optional wrappers forward FCoE, netpoll, timestamping, MACsec, and ethtool operations to the real device.

## Control flow
Header creation inserts a VLAN header when reorder mode is disabled, then delegates lower hard-header creation to the real device. Transmit tags the skb when needed, retargets it to the real device, uses netpoll if active, queues the skb, and updates per-CPU TX stats. Open validates lower link state unless loose binding is set, syncs unicast filters for custom MACs, sends GVRP/MVRP joins, and mirrors carrier. Stop unsyncs multicast/unicast filters and leaves carrier off. Init inherits flags, features, MTU bounds, addresses, header operations, and stats allocation from the real device; destructor frees stats and drops the real-device reference.

## Dependencies
The file depends on Ethernet netdevice helpers, VLAN tag helpers, per-CPU stats, RTNL/RCU for QoS maps, optional FCoE/netpoll/MACsec configs, ethtool, hardware timestamping, and local VLAN registration protocol wrappers.

## Integration points
`vlan.c` calls `vlan_setup()` and several exported helpers. `vlan_netlink.c` configures flags and QoS maps through this file. The network stack invokes `vlan_netdev_ops` for normal device behavior.

## Risks
Software vs hardware tag insertion depends on feature detection and reorder flags. MAC inheritance and unicast filter updates must stay balanced across lower address changes and device stop. Egress QoS mappings are RCU-freed and can be updated repeatedly. Optional pass-through operations must reject cross-netns or unsupported lower-device cases.

## Test/build signals
Tests should cover transmit tag placement, stats updates, MTU limits when lower devices reduce VLAN MTU, custom MAC open/stop, QoS map updates/removal, feature changes, netpoll if configured, and MACsec/FCoE delegation when available.
