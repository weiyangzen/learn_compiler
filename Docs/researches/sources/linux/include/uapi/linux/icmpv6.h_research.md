# Research: sources/linux/include/uapi/linux/icmpv6.h

## Purpose
This header defines IPv6 ICMPv6 UAPI packet layouts, message constants, filter controls, router-advertisement bit accessors, and MLDv2 mode constants.

## Important APIs and Data Structures
`struct icmp6hdr` contains type, code, checksum, and a union for echo, neighbor discovery, router advertisement, and generic data fields. Constants define destination unreachable, packet-too-big, time-exceeded, parameter-problem, echo, MLD, node information, mobile IPv6, router discovery, and extended echo messages. `struct icmp6_filter` and filter macros support socket filtering.

## Control Flow
Packet handling reads `struct icmp6hdr`, branches on `icmp6_type` and `icmp6_code`, and interprets the corresponding union view. Raw socket users configure `ICMPV6_FILTER` to pass or block message classes.

## Dependencies
It includes `<linux/types.h>` and `<asm/byteorder.h>`.

## Integration Points
It integrates with IPv6 raw sockets, ping6/traceroute6 tools, neighbor discovery, router advertisements, MLD, and kernel IPv6 control-message processing.

## Risks
Bitfield layout depends on byte order. ICMPv6 types include both error and informational ranges, so filtering logic must distinguish them. Packet length validation is required before using union aliases.

## Test and Build Signals
Build signals include IPv6 networking tools compiling. Runtime signals include echo request/reply behavior, packet-too-big MTU handling, neighbor/router discovery parsing, and socket filter pass/block behavior.
