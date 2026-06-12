# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_net.c

## Purpose
`rxe_net.c` connects the RXE software RoCE device to the Linux networking stack. It creates and shares per-network-namespace UDP tunnel sockets for RoCEv2 receive, prepares IPv4/IPv6 UDP packets for transmit, handles loopback delivery, registers netdevice notifications, and adds or removes RXE devices over Ethernet netdevices.

## Important APIs/Data Structures
- `rxe_net_add()` allocates an `rxe_dev` and calls the broader RXE device add path.
- `rxe_net_init()` ensures IPv4 and IPv6 RoCE UDP tunnel sockets exist for a net namespace.
- `rxe_prepare()` and `rxe_xmit_packet()` prepare and transmit packet SKBs.
- `rxe_udp_encap_recv()` is the UDP tunnel receive callback that converts a UDP payload into an RXE packet.
- `rxe_find_route4()`, `rxe_find_route6()`, and `rxe_find_route()` resolve and cache routes, including RC QP socket destination caching.
- `rxe_notify()` handles netdevice unregister, MTU changes, and link-state-related events.

## Control Flow
RXE device creation enters through `rxe_net_add()`, while the first device in a namespace triggers `rxe_net_init()` to create UDP tunnel sockets. Incoming UDP traffic reaches `rxe_udp_encap_recv()`, which finds the RXE device from the receiving netdevice or VLAN real device, linearizes the SKB, fills `rxe_pkt_info`, strips UDP, and hands the packet to `rxe_rcv()`.

Transmit starts with `rxe_init_packet()` allocating an SKB from the address vector's GID netdevice. `rxe_prepare()` builds UDP and IP headers through `prepare4()` or `prepare6()`, marks loopback when the destination MAC matches the device, and `rxe_xmit_packet()` validates QP state, generates ICRC, then sends via `ip_local_out()`/`ip6_local_out()` or calls `rxe_loopback()`.

## Dependencies
This file depends on Linux SKB, UDP tunnel, route lookup, netdevice, VLAN, IPv4/IPv6, RDMA address/GID APIs, and RXE-local helpers from `rxe.h`, `rxe_loc.h`, and `rxe_ns.h`.

## Integration Points
The receive callback feeds `rxe_recv.c`; transmit is called by requester/responder packet builders; netdevice notifications trigger RDMA device unregister or port state changes; namespace socket storage comes from `rxe_ns.c`; device registration ultimately connects to `rxe_verbs.c`.

## Risks
Lifetime handling is delicate: receive takes an IB device reference that must be dropped when SKBs are freed, transmit attaches QP and socket references to SKB destructors, and net namespace socket release uses reference-count thresholds. Route caching for RC QPs depends on correct `dst_cookie` validation. `rxe_init_packet()` has a FIXME noting that the netdevice is not held for the lifetime of the SKB.

## Test/Build Signals
Build coverage needs IPv4 and IPv6 configurations, including `CONFIG_IPV6=n`. Runtime signals include device add/delete, namespace teardown, VLAN receive, loopback delivery, MTU change handling, and packet send error counters such as `RXE_CNT_SEND_ERR`.
