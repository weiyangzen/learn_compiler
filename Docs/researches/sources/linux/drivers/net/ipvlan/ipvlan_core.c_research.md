# Research: sources/linux/drivers/net/ipvlan/ipvlan_core.c

## Purpose

`ipvlan_core.c` implements the fast-path packet handling shared by ipvlan devices. It maps IPv4, IPv6, ARP, and selected ICMPv6 neighbor-discovery headers to configured ipvlan addresses, routes outbound L3 traffic through the master device namespace, distributes multicast/broadcast frames through a deferred workqueue, and provides the master-device RX handler used by `ipvlan_main.c`.

## Important APIs/data structures

- Global hash secret: `ipvlan_jhash_secret`, initialized by `ipvlan_init_secret()`, seeds IPv4, IPv6, and multicast MAC filter hashing.
- Address hash APIs: `ipvlan_ht_addr_add()`, `ipvlan_ht_addr_del()`, `ipvlan_find_addr()`, `ipvlan_addr_busy()`, and `ipvlan_addr_lookup()` operate on `struct ipvl_port::hlhead` and each `struct ipvl_dev::addrs`.
- Packet classifier: `ipvlan_get_L3_hdr()` validates and returns ARP, IPv4, IPv6, or ICMPv6 neighbor solicitation headers and reports an `IPVL_*` type.
- Statistics API: `ipvlan_count_rx()` updates per-CPU `struct ipvl_pcpu_stats`; TX accounting is in `ipvlan_main.c`.
- TX/RX entry points: `ipvlan_queue_xmit()` is called by the virtual device `.ndo_start_xmit`; `ipvlan_handle_frame()` is registered as the lower device RX handler.
- Deferred multicast state: `ipvl_port::backlog`, `ipvl_port::wq`, `IPVL_SKB_CB(skb)->tx_pkt`, and per-device `mac_filters`.

## Control flow

Outbound packets enter `ipvlan_queue_xmit()`, validate that an Ethernet header is present, and dispatch by port mode. L2 mode (`ipvlan_xmit_mode_l2()`) handles same-source/same-destination local traffic, multicast enqueue, or direct lower-device transmit. L3/L3S mode (`ipvlan_xmit_mode_l3()`) classifies the L3 header, optionally delivers to another local ipvlan unless private/VEPA rules forbid it, then strips/scrubs L2 context and sends through IPv4 or IPv6 local output routing.

Inbound packets enter `ipvlan_handle_frame()` from the master RX handler. L2 mode passes loopback packets, uses L3 lookup for unicast, and clones multicast/broadcast frames into the backlog for later distribution while letting the original continue to the master. L3 mode parses the L3 header and retargets matching packets to the ipvlan device with `RX_HANDLER_ANOTHER`. L3S mode deliberately returns `RX_HANDLER_PASS` because `ipvlan_l3s.c` handles local input through l3mdev and netfilter hooks.

Multicast/broadcast packets are processed in `ipvlan_process_multicast()`: queued skbs are drained, cloned for matching slave devices whose multicast filter bit is set, delivered via `netif_rx()` or `dev_forward_skb()`, counted, and finally either transmitted out of the master when they originated on TX or freed/consumed for RX-originated frames.

## Dependencies

This file depends on `ipvlan.h` for `struct ipvl_port`, `struct ipvl_dev`, `struct ipvl_addr`, mode/flag helpers, callback storage, hash sizes, and exported prototypes. It uses core networking helpers from `<net/ip.h>` and `<net/flow.h>`, RCU hlist/list iteration, per-CPU stat synchronization, IPv4/IPv6 routing (`ip_route_output_flow()`, `ip6_route_output()`), local output (`ip_local_out()`, `ip6_local_out()`), and skb manipulation helpers.

## Integration points

- Registered as the lower device RX handler by `ipvlan_port_create()` in `ipvlan_main.c`.
- Called from virtual device TX through `ipvlan_start_xmit()` in `ipvlan_main.c`.
- Address hash population/removal is driven by open/stop and address notifier code in `ipvlan_main.c`.
- `ipvlan_addr_lookup()` and `ipvlan_get_L3_hdr()` are reused by `ipvlan_l3s.c`.
- `ipvlan_count_rx()` is exported for ipvtap accounting and L3S netfilter accounting.

## Risks

- Header parsing relies on successful `pskb_may_pull()` and specific protocol layouts; malformed ARP, IPv4, IPv6, or neighbor solicitation packets must be rejected without reading beyond linear data.
- Address lookup uses RCU hash lists and `addrs_lock`; incorrect lock context could race address add/delete with packet steering.
- L3 outbound handling strips L2 headers and changes namespace context; mistakes can leak metadata across namespaces or route using the wrong device.
- Multicast backlog pressure drops packets with `SKB_DROP_REASON_IPVLAN_MULTICAST_BACKLOG`; tuning or regressions here affect broadcast-heavy workloads.
- Private and VEPA mode decisions are security-sensitive because they control local cross-slave delivery.

## Test/build signals

- Build coverage depends on `CONFIG_IPVLAN` and IPv6-dependent branches under `CONFIG_IPV6`.
- Runtime smoke signals include creating ipvlan devices in L2, L3, and L3S modes; assigning unique IPv4/IPv6 addresses; checking duplicate-address rejection; and verifying same-host, external, multicast, broadcast, and ARP/ND traffic paths.
- Packet counters exposed through `ndo_get_stats64` should reflect RX success, RX multicast, RX errors, TX packets, and drops.
- Stress tests should include multicast backlog saturation, interface down/up transitions, malformed L3 headers, and IPv6 disabled builds.
