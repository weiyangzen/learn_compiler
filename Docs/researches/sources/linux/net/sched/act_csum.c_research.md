# Research: sources/linux/net/sched/act_csum.c

## Purpose
This file implements the `csum` tc action, recalculating selected packet checksums after previous packet-editing actions have modified headers or payload.

## Important APIs/Data Structures
- `tcf_csum_act()` is the action entry.
- `tcf_csum_init()` installs `update_flags` and control action.
- Helpers recalculate IPv4 header, ICMP, IGMP, ICMPv6, TCP, UDP, UDPLite, and SCTP checksums.
- `struct tcf_csum_params` stores RCU-managed update flags and action.
- `act_csum_ops` registers kind `"csum"` and exposes flow offload setup.

## Control Flow
Initialization parses `TCA_CSUM_PARMS`, allocates or reuses an action, validates the control action, and swaps params under lock. Execution updates stats, honors explicit `TC_ACT_SHOT`, detects the packet protocol including stacked VLAN headers, recalculates requested IPv4/IPv6 checksums, restores any pulled VLAN headers, and drops on malformed or unwritable data.

## Dependencies
The file depends on INET, skb pull/write helpers, IPv4/IPv6/TCP/UDP/SCTP checksum helpers, VLAN protocol handling, tc action core, and netlink attributes.

## Integration Points
The action is typically used after `pedit`, tunnel, or other mangling actions. Offload maps it to `FLOW_ACTION_CSUM` with the configured checksum flags.

## Risks
Checksum updates require enough linear data and writable headers. IPv6 extension walking, jumbo options, fragments, GSO packets, and VLAN pull/restore behavior are key edge cases. Failure paths deliberately drop packets.

## Test/Build Signals
Build requires `CONFIG_NET_ACT_CSUM` and INET. Tests should cover each checksum flag, IPv4/IPv6, VLAN encapsulation, GSO bypasses, malformed short packets, dump output, and hardware offload translation.
