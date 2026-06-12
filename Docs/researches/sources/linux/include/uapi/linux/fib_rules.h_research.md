# Research: sources/linux/include/uapi/linux/fib_rules.h

## Purpose
This header defines netlink ABI structures and attributes for routing policy database rules.

## Important APIs/Data Structures
`struct fib_rule_hdr` carries address family, source/destination prefix lengths, TOS, table, action, and flags. `fib_rule_uid_range` and `fib_rule_port_range` define match ranges. `FIB_RULE_*` flags describe permanent, inverted, unresolved, detached-interface, and source-address lookup behavior. `FRA_*` attributes cover destination/source, interfaces, goto, priority, fwmark/mask, table, suppressors, l3mdev, UID range, protocol, IP protocol, port ranges, DSCP, and flowlabel masks. `FR_ACT_*` defines rule actions.

## Control Flow
The runtime flow is rtnetlink based: userspace sends rule add/delete/get messages with `fib_rule_hdr` and `FRA_*` attributes; the kernel evaluates rules by priority and applies `FR_ACT_*` actions.

## Dependencies
It includes `linux/types.h` and `linux/rtnetlink.h`.

## Integration Points
It integrates with `ip rule`, routing daemons, policy routing, l3mdev/VRF handling, netfilter mark routing, UID-based routing, and transport-port based routing.

## Risks
Netlink attributes are append-only ABI. Match fields have family-specific interpretation, and flags such as detached interface indicate stale references. Incorrect masks or overlapping attributes can create surprising routing decisions.

## Test/Build Signals
Build validation is rtnetlink consumer compilation. Runtime tests should add, dump, and delete rules for multiple families and verify priority ordering, goto behavior, UID/port/DSCP/flowlabel matches, and invalid attribute rejection.
