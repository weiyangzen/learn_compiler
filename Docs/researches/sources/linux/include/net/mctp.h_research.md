# Research: sources/linux/include/net/mctp.h

## Purpose
This header defines core Management Component Transport Protocol networking state: packet header layout, socket state, tag/key tracking, skb control block data, routing, destinations, neighbours, and subsystem init/exit declarations.

## Important APIs and Data Structures
Important structures are `struct mctp_hdr` for the on-wire header; `struct mctp_sock` for socket bindings, tag ownership, key lists, and flow tracking; `struct mctp_sk_key` for local/peer EID, tag, validity, expiry, reassembly, and route binding; `struct mctp_skb_cb` for per-skb metadata; `struct mctp_route`, `struct mctp_dst`, and `struct mctp_neigh`. Helpers classify null, broadcast, and unicast EIDs, access the MCTP header and skb control block, allocate/release tags, look up routes, and manage local routes/neighbours/devices.

## Control Flow
Transmit code resolves a `mctp_dst`, allocates or finds a socket tag key, fills skb control metadata, and calls `mctp_local_output()`. Receive/reassembly paths use key state, SOM/EOM/sequence/tag bits, and route information to deliver to sockets. Device, route, and neighbour init/exit functions establish per-subsystem state.

## Dependencies
The header depends on sockets, sk_buffs, timers, refcounts, spinlocks, routes, net namespaces, ifindex addressing, and MCTP UAPI types. It also forward-declares `mctp_dev` and physical binding identifiers.

## Integration Points
It ties MCTP sockets, routing tables, netdevices, and neighbour resolution together. `mctpdevice.h` supplies the device side, while this header supplies route and socket objects used by protocol send/receive paths.

## Risks
The risks are tag lifetime leaks, reassembly timeout mistakes, incorrect EID matching for broadcast/null addresses, route reference leaks, and skb control block misuse. Sequence and TO/SOM/EOM flag handling must match the protocol for multi-packet messages.

## Test and Build Signals
Build signals are MCTP core, route, socket, neighbour, and device code compiling against these declarations. Runtime signals include route add/remove, local EID registration, neighbour lookup, tag allocation/release, fragmented message reassembly, and default-net selection.
