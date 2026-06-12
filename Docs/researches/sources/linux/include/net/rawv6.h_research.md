# Research: sources/linux/include/net/rawv6.h

## Purpose
Declares IPv6 raw socket internals, matching, local delivery, ICMPv6 error delivery, receive handler, and mobility-header filter hooks.

## Important APIs/Data Structures
`raw_v6_hashinfo`, `raw_v6_match`, `raw6_icmp_error`, `raw6_local_deliver`, `rawv6_rcv`, and MH filter register/unregister helpers.

Source inventory: 1 structs, 0 enums, 0 callback typedefs, 0 macros, and 7 function declarations or inline helpers. Representative structs: `sk_buff`. Representative enums: none found in this header. Representative macros: none found in this header. Representative functions/helpers: `raw_v6_match`, `raw_abort`, `raw6_icmp_error`, `raw6_local_deliver`, `rawv6_rcv`, `rawv6_mh_filter_register`, `rawv6_mh_filter_unregister`.

## Control Flow
IPv6 local delivery and ICMPv6 error paths match packets to raw sockets, pass received SKBs to socket queues, and optionally consult registered mobility-header filters.

## Dependencies
The header includes `<net/protocol.h>`, `<net/raw.h>`. Its include guard is `_NET_RAWV6_H`. Conditional build behavior is present through `CONFIG_`, `#if `.

## Integration Points
Complements `raw.h` for AF_INET6 raw sockets and IPv6 protocol dispatch.

## Risks
Filter callbacks and socket matching run in packet receive paths; unregister ordering and namespace/device matching must prevent stale callbacks or cross-socket delivery.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/rawv6.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
