# Research: sources/linux/include/trace/events/bridge.h

## Purpose
This header defines the `bridge` trace system for Linux bridge forwarding database and multicast database events. It captures FDB additions, external learn additions, deletions, updates, and MDB full conditions.

## Important APIs/Data Structures
Events are `br_fdb_add`, `br_fdb_external_learn_add`, `fdb_delete`, `br_fdb_update`, and `br_mdb_full`. They snapshot `struct net_bridge`, `struct net_bridge_port`, `struct net_bridge_fdb_entry`, `struct ndmsg`, `struct net_device`, and `struct br_ip` state.

## Control Flow
FDB events copy bridge/port device names, Ethernet addresses, VLAN ids, netlink flags, neighbor flags, and update flags. `br_mdb_full` converts IPv4 groups to IPv4-mapped IPv6 addresses, copies IPv6 groups when IPv6 is enabled, or records raw multicast MAC addresses for non-IP groups.

## Dependencies
It includes `linux/netdevice.h`, `linux/tracepoint.h`, and the bridge private header via a relative path. It uses Ethernet, IPv4, IPv6, and VLAN constants and formatting helpers.

## Integration Points
Bridge code can expose FDB/MDB state transitions under `bridge:*`, enabling diagnosis of learned MAC entries, external learning, deletion, and multicast table pressure.

## Risks
The header depends on a private bridge header path, binding it tightly to in-tree layout. `br_fdb_update` assumes a non-NULL source port, while other events explicitly handle NULL ports.

## Test/Build Signals
Signals include successful builds with bridge internals visible, correct IPv4/IPv6 conditional compilation, and runtime traces showing device names, MACs, VLAN ids, FDB flags, and MDB group addresses.
