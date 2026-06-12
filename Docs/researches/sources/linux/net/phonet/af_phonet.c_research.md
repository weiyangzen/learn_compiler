# Research: sources/linux/net/phonet/af_phonet.c

## Purpose

`af_phonet.c` is the core Phonet protocol family implementation. It registers `PF_PHONET`, creates Phonet sockets through protocol modules, sends and receives Phonet packets, routes or loops them locally, and handles common unreachable/reset responses.

## Important APIs and Data Structures

`proto_tab[PHONET_NPROTO]` stores registered transport protocols as `struct phonet_protocol` pointers under RCU. Public exports include `phonet_header_ops`, `pn_skb_send()`, `phonet_proto_register()`, and `phonet_proto_unregister()`. The packet receive path is `phonet_rcv()` registered through `phonet_packet_type`. Socket creation is handled by `pn_socket_create()`.

## Control Flow

Module init initializes Phonet device/per-net state, socket hash tables, registers the `PF_PHONET` family, installs an `ETH_P_PHONET` packet tap, registers sysctl state, and registers the ISI datagram protocol. Socket creation selects a default protocol from socket type, optionally requests the protocol module, allocates a socket using the selected proto, and installs protocol-specific ops. Outbound packets enter `pn_skb_send()`, resolve destination/resource routing and source address, then call `pn_send()` to build the Phonet header and transmit or loop back. Inbound frames enter `phonet_rcv()`, validate length, trim to advertised payload, deliver broadcast/resource/object traffic to sockets, generate common errors for local misses, or route to another Phonet device.

## Dependencies

The file depends on Phonet address/route helpers from `pn_dev.c`, socket/resource lookup from `socket.c`, datagram registration from `datagram.c`, sysctl registration, netdevice header operations, packet taps, module refcounts, RCU, and skbuff parsing.

## Integration Points

It is the binding layer between userspace `AF_PHONET` sockets, registered Phonet transport protocols, Phonet netdevices, and rtnetlink-managed Phonet addressing. `pep.c` and `datagram.c` register their transports through the exported protocol table.

## Risks

Destination resolution has many branches: bound device, local loopback, resource routing, default route, and route output. Lifetime correctness depends on `dev_put()` after all paths and RCU-safe protocol table lookup. Error responses must avoid responding to error messages. The source snapshot includes a suspicious brace pattern around resource routing in `pn_skb_send()`, so builds should catch syntax/control-flow regressions in this area.

## Test and Build Signals

Validation should cover module init unwind, datagram and pipe socket creation, protocol autoload aliases, local delivery, broadcast delivery, resource delivery, route forwarding, address deletion races with loopback, and generated object-unreachable/reset indications. Build should cover modular and built-in `PHONET`.
