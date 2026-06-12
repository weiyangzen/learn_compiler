# Research: sources/linux/drivers/net/veth.c

## Purpose

`veth.c` implements the Linux virtual Ethernet pair driver. A veth device is created with a peer, and packets transmitted on one end are delivered to the other end. The driver integrates with rtnetlink for pair creation/deletion, the netdevice API for packet TX/RX and feature management, ethtool for reporting stats and channels, and XDP/NAPI/page-pool infrastructure for fast-path processing, redirects, XDP_TX, metadata, and GRO.

The driver is used heavily by network namespaces, containers, bridges, and virtualized topologies because it provides a software Ethernet link with paired interfaces that may live in different network namespaces.

## Important APIs and Data Structures

- `struct veth_priv` is the per-netdev private state. It stores the RCU-protected peer device, dropped TX counter, attached XDP program pointer, receive queue array, and requested headroom.
- `struct veth_rq` is per-RX-queue state. It owns NAPI state, RCU-visible NAPI pointer, device pointer, per-queue XDP program pointer, XDP memory info, synchronized stats, RX notification mask, `ptr_ring` for queued skb/XDP frames, XDP RX queue registration, and page pool.
- `struct veth_stats` and `struct veth_rq_stats` hold per-queue RX/XDP/drop counters protected by `u64_stats_sync`.
- `struct veth_xdp_buff` wraps `struct xdp_buff` with an optional skb pointer for XDP metadata kfunc-style callbacks.
- `veth_xmit()` is the `ndo_start_xmit` path. It looks up the peer, optionally routes packets through peer NAPI/GRO/XDP handling, forwards skbs, accounts success, and applies backpressure when the peer ring is full.
- `veth_xdp_xmit()` and `veth_ndo_xdp_xmit()` enqueue XDP frames into the peer receive queue.
- `veth_poll()` is the NAPI poll function that drains the `ptr_ring`, runs XDP, performs GRO receive, flushes redirect/TX batches, and wakes stopped peer TX queues.
- `veth_xdp_set()` attaches or detaches XDP programs, validates peer presence, MTU limits, and queue counts, and adjusts peer features and max MTU.
- `veth_set_channels()` changes real RX/TX queue counts with checks to preserve XDP queue assumptions.
- `veth_newlink()` creates and registers a peer plus the requested device, links their private peer pointers, initializes queues, disables GRO by default, and sets XDP feature flags.
- `veth_dellink()` detaches both peers and queues both netdevs for unregister.

## Control Flow

Module init calls `rtnl_link_register(&veth_link_ops)`, making `kind = "veth"` available to rtnetlink. `veth_setup()` initializes each new netdev with Ethernet defaults, veth netdev ops, XDP metadata ops, ethtool ops, software offload features, no-queue behavior, live address changes, phony headroom, per-CPU software stats, and default MTU limits.

Pair creation runs through `veth_newlink()`. It parses optional `VETH_INFO_PEER` netlink data, creates the peer first using `rtnl_create_link()`, randomizes addresses when not supplied, registers and configures the peer, then names and registers the requested device. After both devices exist, it stores RCU peer pointers in both private structs, initializes queue counts, disables GRO by default for compatibility, and computes XDP feature availability.

Opening a device in `veth_open()` requires a peer. If an XDP program is already attached, it enables XDP resources; otherwise, requested GRO enables NAPI resources. When the peer is up, carrier is turned on for both ends. Closing carrier-offlines both ends and tears down XDP or GRO NAPI resources as needed.

The normal skb TX path starts in `veth_xmit()`. It RCU-dereferences the peer, validates that an Ethernet header is present, chooses the peer RX queue from `skb_get_queue_mapping()`, decides whether to use NAPI based on the peer's NAPI pointer and GRO eligibility, timestamps the skb, and calls `veth_forward_skb()`. Without NAPI it forwards directly into `__netif_rx()`; with NAPI it enqueues into the peer `ptr_ring` and schedules peer NAPI. A full ring may stop the TX queue and rely on the peer NAPI poll to wake it later.

The XDP receive path is split by object type. `veth_xdp_rcv()` drains up to budget entries from the queue; tagged pointers are XDP frames from `ndo_xdp_xmit`, untagged pointers are skbs from normal TX. `veth_xdp_rcv_one()` runs an attached program on XDP frames and handles PASS, TX, REDIRECT, DROP, and ABORTED. `veth_xdp_rcv_skb()` converts skbs to XDP buffers when an XDP program exists, tracks head/tail/data metadata adjustments, updates skb fields after PASS, or consumes/returns buffers for TX/REDIRECT/DROP. Passed XDP frames are bulk-built into skbs by `veth_xdp_rcv_bulk_skb()`.

NAPI polling in `veth_poll()` sets no-direct frame return mode, drains receive entries, flushes XDP redirects and XDP_TX batches, completes NAPI when below budget, handles the notification mask with memory barriers, reschedules if the ring is not empty, and wakes a stopped peer TX queue once backpressure has been relieved.

Feature and configuration changes are active. `veth_set_features()` enables or disables NAPI when GRO changes on an up device without XDP. `veth_set_channels()` validates requested queue counts, temporarily drops carrier on both ends, enables resources for newly added RX queues, applies real queue counts, rolls back when possible, disables old resources, restores carrier, and updates XDP feature flags. `veth_xdp_set()` validates XDP prerequisites, enables or disables XDP resources on up devices, adjusts peer GSO and MTU limits, updates redirect-target feature flags, and drops old BPF program references.

Deletion through `veth_dellink()` clears the RCU peer pointer for the selected device and, if present, its peer, then queues both devices for unregister.

## Dependencies

This file depends on the Linux netdevice core, rtnetlink link operations, Ethernet helpers, skb forwarding and GRO receive APIs, ethtool APIs, per-CPU software stats, `u64_stats_sync`, BPF/XDP APIs, XDP metadata support, `ptr_ring`, page pool helpers, RCU, net namespace support, VLAN tag helpers, timestamp/hash skb helpers, feature negotiation helpers, and optional netpoll support.

The public userspace contract is through rtnetlink `kind = "veth"` and `VETH_INFO_PEER` attributes from `<linux/veth.h>`. Runtime packet integration occurs through `net_device_ops`, `ethtool_ops`, and XDP hooks.

## Integration Points

- Rtnetlink integrates through `veth_link_ops` with `.setup`, `.validate`, `.newlink`, `.dellink`, `.policy`, `.peer_type`, `.get_link_net`, and queue-count callbacks.
- The network stack integrates through `veth_netdev_ops`, including TX, stats, feature changes, BPF/XDP setup, XDP xmit, peer lookup, RX headroom, and iflink reporting.
- Ettool integrates through `veth_ethtool_ops`, exposing driver info, synthetic 10 Gbps full-duplex link settings, peer ifindex, per-queue RX/XDP/TX stats, page-pool stats, and channel get/set.
- XDP integrates through `ndo_bpf`, `ndo_xdp_xmit`, per-queue `xdp_rxq_info`, page-pool backed skb copy-on-write, redirect flushing, XDP_TX batching, and metadata callbacks for timestamp, hash, and VLAN tag.
- Peer feature coupling is central: attaching XDP on one side affects the peer's GSO features and max MTU, queue counts must satisfy peer TX-to-RX requirements, and carrier state is coordinated between peers.
- Network namespaces integrate through peer creation in the requested peer net and `veth_get_link_net()`.

## Risks

- Peer pointers are RCU-protected and are read in TX, stats, feature, and metadata paths. Incorrect locking or dereference context would risk use-after-free or stale peer state.
- XDP resource state spans NAPI, `ptr_ring`, page pool, `xdp_rxq_info`, per-queue program pointers, feature flags, peer MTU, and peer GSO features. Partial failure paths must unwind exactly.
- Queue count changes while up are complex because XDP requires the receiver's RX queues to cover the peer's TX queues. Rollback has a documented warning path when RX restoration fails after a TX queue change failure.
- Backpressure depends on stopping a TX queue when the peer `ptr_ring` is full and waking it in `veth_poll()`. Missed scheduling or memory-barrier mistakes could stall traffic.
- Converting skbs to XDP buffers has constraints around shared skbs, locked heads, frags, headroom, and page-pool copy-on-write. Bugs here can corrupt skb layout or leak references.
- XDP metadata callbacks return `-ENODATA` for pure XDP frames without skb backing, so callers must tolerate metadata absence depending on ingress path.
- GRO is disabled by default for compatibility, but enabling it changes delivery through NAPI and can alter aggregation behavior and latency.
- The driver marks many software offloads as supported. Feature negotiation with XDP and peer devices must remain consistent to avoid packets exceeding peer MTU/headroom limits.

## Test and Build Signals

- Build signals include successful compilation with rtnetlink, netdevice, BPF/XDP, page-pool, and optional `CONFIG_PAGE_POOL_STATS` or `CONFIG_NET_POLL_CONTROLLER` combinations.
- Module registration should expose rtnetlink link kind `veth` and module alias `rtnl-link-veth`.
- Basic runtime signals include `ip link add <a> type veth peer name <b>`, both devices registering, `iflink` showing the peer index, carrier turning on only when both ends are up, and deletion unregistering both ends.
- Packet tests should cover unicast, multicast/no-op RX mode, namespace crossing, bridge attachment, MTU validation, address validation, and peer-down/no-peer failures.
- Ettool tests should check stats names/counts, peer ifindex, synthetic link settings, page-pool stats placement, and channel changes.
- XDP tests should cover attach/detach, peer missing rejection, peer MTU-too-large rejection, queue-count rejection, XDP_PASS, XDP_DROP, XDP_ABORTED, XDP_TX, XDP_REDIRECT, fragmented XDP support, metadata timestamp/hash/VLAN paths, and peer feature/MTU restoration after detach.
- Stress tests should include full `ptr_ring` backpressure, concurrent traffic during channel changes, up/down with XDP and GRO enabled, deletion during traffic, and per-queue stats consistency under 32-bit-style `u64_stats_sync` retry behavior.
