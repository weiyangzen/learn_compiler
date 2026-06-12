# Research: sources/linux/include/net/phonet/phonet.h

## Purpose
Declares core Phonet socket state, socket lookup/bind helpers, SKB address extraction helpers, protocol registration, and Phonet proto ops.

## Important APIs/Data Structures
`struct pn_sock`, `struct phonet_protocol`, `pn_sk`, `pn_find_sock_by_sa`, resource bind/unbind helpers, `pn_skb_send`, `pn_hdr`, `pn_msg`, address extraction helpers, and `phonet_proto_register`.

Source inventory: 5 structs, 0 enums, 0 callback typedefs, 1 macros, and 25 function declarations or inline helpers. Representative structs: `pn_sock`, `sock`, `phonethdr`, `phonet_protocol`, `proto`. Representative enums: none found in this header. Representative macros: `MAX_PHONET_HEADER`. Representative functions/helpers: `pn_sk`, `pn_sock_init`, `pn_find_sock_by_sa`, `pn_deliver_sock_broadcast`, `phonet_get_local_port_range`, `pn_sock_hash`, `pn_sock_unhash`, `pn_sock_get_port`, `pn_find_sock_by_res`, `pn_sock_bind_res`, plus 15 more.

## Control Flow
Phonet sockets are hashed by address/resource, SKBs carry Phonet headers and message payloads, send paths format source/destination object addresses, and registered protocol handlers receive demultiplexed traffic.

## Dependencies
The header includes `<linux/phonet.h>`, `<linux/skbuff.h>`, `<net/sock.h>`. Its include guard is `AF_PHONET_H`. No major conditional compilation branch is visible in this header.

## Integration Points
Core contract for Phonet datagram/stream sockets, protocol modules, net namespace lookups, sysctl setup, and ISI registration.

## Risks
Address bit packing in `sockaddr_pn`, resource binding uniqueness, and SKB header offsets must remain consistent with Phonet packet layout.

## Test/Build Signals
Useful signals are successful compilation of translation units that include `sources/linux/include/net/phonet/phonet.h`, sparse or compiler warnings around the inline helpers and packed structures, and subsystem-specific build coverage for any config-gated branches. For ABI-style headers, additional confidence comes from netlink, packet-format, or driver tests that exercise the declared constants and structures without changing their numeric values or layout.
