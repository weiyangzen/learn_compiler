# Research: sources/linux/include/uapi/linux/l2tp.h

## Purpose
This header defines the UAPI for L2TPv3 over IP sockets and the generic netlink control family used to create, modify, delete, and inspect L2TP tunnels and sessions.

## Important APIs/data structures
- `struct sockaddr_l2tpip` and `struct sockaddr_l2tpip6` mirror IPv4/IPv6 socket address prefixes and append an L2TP tunnel connection ID.
- `L2TP_CMD_*` enumerates generic netlink commands for tunnel/session create, delete, modify, and get.
- `L2TP_ATTR_*` defines netlink attributes for pseudowire type, encapsulation, interface name, connection/session IDs, cookies, sequencing, UDP checksum options, IPv4/IPv6 endpoints, ports, MTU/MRU, and nested statistics.
- `L2TP_ATTR_STATS_*` defines u64 packet/byte/error counters and discard reasons.
- Enums `l2tp_pwtype`, `l2tp_l2spec_type`, `l2tp_encap_type`, `l2tp_seqmode`, and `l2tp_debug_flags` define control-plane value spaces.

## Control flow
Userspace either binds/connects AF_L2TPIP/AF_L2TPIP6 sockets using the sockaddr layouts or controls kernel L2TP through the `l2tp` generic netlink family. Netlink messages select a command, include the valid TLVs described by comments, and may receive object descriptions or nested stats.

## Dependencies
The header depends on `linux/types.h`, `linux/socket.h`, `linux/in.h`, and `linux/in6.h` for integer, sockaddr, and IP address types.

## Integration points
It integrates with kernel L2TP tunnel/session management, iproute-style control utilities, PPP/Ethernet pseudowire setup, UDP or raw IP encapsulation, and generic netlink family discovery under `L2TP_GENL_NAME`.

## Risks
Several attributes and debug/sequence modes are marked unused, so new userspace should not infer behavior from their presence. Socket address fields must keep the same prefix layout as `sockaddr_in`/`sockaddr_in6`. Netlink attribute numbering is ABI-stable; additions must append before max sentinels. Cookie sizes and endpoint address families must be validated by callers and kernel policy.

## Test/build signals
Signals include UAPI compile tests, generic netlink policy tests for all command/attribute combinations, socket bind/connect tests for IPv4 and IPv6 L2TP, and tunnel/session statistics retrieval through `L2TP_ATTR_STATS`.
