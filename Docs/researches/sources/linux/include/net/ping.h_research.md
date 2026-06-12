# Research: sources/linux/include/net/ping.h

## Purpose
Declares the IPv4/IPv6 ping socket protocol internals, hash table sizing, fake header metadata, proc iteration state, and send/receive helpers.

## Important APIs/Data Structures
`struct pingv6_ops`, `struct ping_iter_state`, `struct pingfakehdr`, `ping_get_port`, bind/close/init helpers, send/recv helpers, `ping_rcv`, proc seq functions, and init/exit hooks.

Source inventory: 7 structs, 1 enums, 0 callback typedefs, 3 macros, and 16 function declarations or inline helpers. Representative structs: `pingv6_ops`, `msghdr`, `sk_buff`, `ping_iter_state`, `seq_net_private`, `pingfakehdr`, `icmphdr`. Representative enums: `skb_drop_reason`. Representative macros: `PING_HTABLE_SIZE`, `PING_HTABLE_MASK`, `GID_T_MAX`. Representative functions/helpers: `ping_get_port`, `ping_unhash`, `ping_init_sock`, `ping_close`, `ping_bind`, `ping_err`, `ping_getfrag`, `ping_recvmsg`, `ping_common_sendmsg`, `ping_queue_rcv_skb`, plus 6 more.

## Control Flow
Ping sockets are assigned identifiers, hashed for receive lookup, bind and send messages build ICMP/ICMPv6 traffic, receive paths queue SKBs or report errors, and proc iterators expose socket state.

## Dependencies
The header includes `<net/icmp.h>`, `<net/netns/hash.h>`. Its include guard is `_PING_H`. Conditional build behavior is present through `CONFIG_`, `IS_ENABLED`, `#ifdef`, `#if `.

## Integration Points
Integrates ICMP ping sockets with inet protocols, IPv6 ops, procfs, socket bind/sendmsg/recvmsg paths, and drop-reason reporting.

## Risks
Identifier allocation, namespace/GID restrictions, IPv4 versus IPv6 callback selection, and raw SKB error paths are shared with socket user space and must remain stable.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/ping.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
