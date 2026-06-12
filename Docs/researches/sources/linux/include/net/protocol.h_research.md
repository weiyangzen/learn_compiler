# Research: sources/linux/include/net/protocol.h

## Purpose
Declares IPv4/IPv6 protocol dispatch tables, offload tables, inet protocol switch entries, and registration APIs.

## Important APIs/Data Structures
`struct net_protocol`, `struct inet6_protocol`, `struct net_offload`, `struct inet_protosw`, `inet_add_protocol`, `inet_del_protocol`, offload registration, and inet/inet6 protosw registration.

Source inventory: 8 structs, 0 enums, 0 callback typedefs, 7 macros, and 12 function declarations or inline helpers. Representative structs: `net_protocol`, `inet6_protocol`, `inet6_skb_parm`, `net_offload`, `offload_callbacks`, `inet_protosw`, `list_head`, `proto`. Representative enums: none found in this header. Representative macros: `MAX_INET_PROTOS`, `INET6_PROTO_NOPOLICY`, `INET6_PROTO_FINAL`, `INET6_PROTO_GSO_EXTHDR`, `INET_PROTOSW_REUSE`, `INET_PROTOSW_PERMANENT`, `INET_PROTOSW_ICSK`. Representative functions/helpers: `inet_add_protocol`, `inet_del_protocol`, `inet_add_offload`, `inet_del_offload`, `inet_register_protosw`, `inet_unregister_protosw`, `inet6_add_protocol`, `inet6_del_protocol`, `inet6_register_protosw`, `inet6_unregister_protosw`, plus 2 more.

## Control Flow
Protocol modules register receive/error callbacks and socket protocol switch entries by protocol number; packet receive paths index RCU-protected tables, and offload paths use matching GSO/GRO callbacks.

## Dependencies
The header includes `<linux/in6.h>`, `<linux/skbuff.h>`, `<linux/ipv6.h>`, `<linux/netdevice.h>`. Its include guard is `_PROTOCOL_H`. Conditional build behavior is present through `CONFIG_`, `IS_ENABLED`, `#if `.

## Integration Points
Core contract for IP protocol handlers, IPv6 handlers, transport socket types, GRO/GSO offloads, and inet socket creation.

## Risks
Protocol number arrays are fixed at 256 entries and RCU protected. Register/unregister ordering and permanent protosw flags affect module unload and packet dispatch safety.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/protocol.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
