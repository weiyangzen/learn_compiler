# Research: sources/linux/include/net/raw.h

## Purpose
Declares IPv4 raw socket internals, hash table state, receive/deliver helpers, proc iteration, and raw socket extension state.

## Important APIs/Data Structures
`raw_prot`, `raw_v4_hashinfo`, `struct raw_hashinfo`, `struct raw_iter_state`, `struct raw_sock`, `raw_hashfunc`, `raw_hashinfo_init`, matching/delivery functions, proc init/exit, and hash/unhash helpers.

Source inventory: 8 structs, 0 enums, 0 callback typedefs, 3 macros, and 19 function declarations or inline helpers. Representative structs: `raw_hashinfo`, `hlist_head`, `raw_iter_state`, `seq_net_private`, `raw_sock`, `inet_sock`, `icmp_filter`, `numa_drop_counters`. Representative enums: none found in this header. Representative macros: `RAW_HTABLE_LOG`, `RAW_HTABLE_SIZE`, `raw_sk`. Representative functions/helpers: `raw_v4_match`, `raw_abort`, `raw_icmp_error`, `raw_local_deliver`, `raw_rcv`, `raw_hashfunc`, `hash_32`, `raw_hashinfo_init`, `raw_proc_init`, `raw_proc_exit`, plus 9 more.

## Control Flow
Raw IPv4 sockets are hashed by net namespace and protocol, receive paths match incoming packets to sockets, deliver or report ICMP errors, and proc seq iterators walk hash buckets.

## Dependencies
The header includes `<net/inet_sock.h>`, `<net/protocol.h>`, `<net/netns/hash.h>`, `<linux/hash.h>`, `<linux/icmp.h>`. Its include guard is `_RAW_H`. Conditional build behavior is present through `CONFIG_`, `IS_ENABLED`, `#ifdef`, `#if `.

## Integration Points
Used by AF_INET raw sockets, IP local delivery, ICMP error delivery, procfs, and protocol registration.

## Risks
Hashing mixes namespace and protocol; incorrect match logic can leak packets across namespaces, bypass bound-device checks, or miss error delivery.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/raw.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
