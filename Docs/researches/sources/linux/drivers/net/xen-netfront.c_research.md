# Research: sources/linux/drivers/net/xen-netfront.c

## Purpose
This file implements the Xen virtual Ethernet frontend driver used by guest domains. It creates a Linux netdev, negotiates features with the backend over XenStore, shares TX/RX rings through grant references, binds event channels, transmits guest skbs to the backend, receives backend responses into skbs, and supports multi-queue, checksum/GSO offloads, XDP, suspend/resume, sysfs, and ethtool stats.

## Important APIs/Data Structures
The module registers a xenbus frontend driver through `netfront_driver`. `struct netfront_info` owns the netdev, xenbus device, queue array, per-cpu stats, XDP feature state, trust/bounce policy, and broken-device flag. `struct netfront_queue` owns one TX/RX ring pair, event channels/IRQs, NAPI, grant-ref pools, outstanding TX/RX skb arrays, RX page pool, and XDP RX queue metadata.

Important operations include `xennet_start_xmit`, `xennet_poll`, `xennet_xdp`, `xennet_xdp_xmit`, `talk_to_netback`, `xennet_connect`, `netback_changed`, `xennet_disconnect_backend`, `netfront_resume`, and `xennet_remove`.

## Control Flow
Probe allocates the netdev and per-cpu stats, then waits for the backend to leave closed/unknown state. When the backend reaches `InitWait`, `xennet_connect` verifies RX-copy support and calls `talk_to_netback`. That function reads backend features, chooses queue count, reads the MAC, creates queues/page pools/NAPI, sets up grant-backed rings and event channels, writes ring refs/event channels and frontend feature requests to XenStore, and returns to connect the netdev.

TX begins in `xennet_start_xmit`: it checks size and feature constraints, optionally bounces the skb to zeroed aligned pages for untrusted backends, splits the skb head/frags into grant-backed TX requests, writes GSO/checksum extras, marks IDs pending, pushes requests, notifies the backend, updates per-cpu stats, and stops the queue if ring space is low. TX responses are reclaimed by `xennet_tx_buf_gc`.

RX uses pre-granted page-pool pages from `xennet_alloc_rx_buffers`. NAPI `xennet_poll` drains RX responses, validates slots, reads extra-info, ends grant access, optionally runs XDP, builds skb frags, handles GSO/checksum metadata, passes packets to GRO, refills RX buffers, and completes NAPI with ring event handling.

## Dependencies
The driver depends on Linux netdev, NAPI, ethtool, sysfs, per-cpu u64 stats, skb/GSO/checksum helpers, BPF/XDP and page_pool APIs, Xen xenbus, event channels, grant tables, Xen netif ring ABI, platform PV NIC detection, and Xen memory/grant interfaces.

## Integration Points
The counterpart backend is `xen-netback`. XenStore keys exchange feature flags, queue counts, ring refs, event channels, RX-copy requests, XDP headroom state, and MAC addresses. The Linux networking stack enters through `net_device_ops`; XDP enters through `ndo_bpf` and `ndo_xdp_xmit`; sysfs exposes fixed RX buffer attributes; ethtool exposes the checksum-fixup counter. Suspend/resume reuses the netdev while rebuilding backend rings.

## Risks
The backend may be untrusted, so the `trusted` parameter and XenStore `trusted` key can force skb bouncing to avoid leaking adjacent page contents through grants. Ring response validation is security-sensitive; invalid IDs, producer overflows, bad grant refs, impossible RX offsets/statuses, and producer rollback mark the device broken. XDP support requires backend headroom negotiation and blocks MTUs above the XDP page-room limit. Reconnect paths must destroy old queues and grant access without racing NAPI or netdev users.

## Test/Build Signals
Build requires Xen PV NIC support and netfront registration. Runtime signals include `Initialising Xen virtual ethernet driver`, netdev registration, XenStore keys for one or multiple queues, split/shared IRQ binding, successful TX/RX traffic, GSO/checksum offload negotiation through `netdev_update_features`, XDP attach/detach with backend reconfiguration, bounce logging for untrusted backends, clean suspend/resume reconnect, fixed `rxbuf_*` sysfs reads, and ethtool `rx_gso_checksum_fixup` updates.
