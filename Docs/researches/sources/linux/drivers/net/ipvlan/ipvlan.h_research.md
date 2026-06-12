# Research: sources/linux/drivers/net/ipvlan/ipvlan.h

## Purpose

This header defines the internal data structures, constants, inline helpers, and cross-file prototypes for the ipvlan driver.

## Important APIs/Data Structures

- `IPVLAN_DRV`, `IPV_DRV_VER`, hash sizing constants, MAC-filter bitmap constants, and `IPVLAN_QBACKLOG_LIMIT` define driver identity and table/backlog sizing.
- `ipvl_hdr_type` classifies parsed packet headers as IPv6, ICMPv6, IPv4, or ARP.
- `struct ipvl_pcpu_stats` stores per-CPU packet, byte, multicast, error, and drop counters with `u64_stats_sync`.
- `struct ipvl_dev` represents each ipvlan netdevice and its address list, parent port, physical device, stats, filters, and features.
- `struct ipvl_addr` represents an IPv4 or IPv6 address linked into both hash and device lists with RCU teardown.
- `struct ipvl_port` represents the lower-device port with hash buckets, ipvlan list, flags, workqueue backlog, ID allocator, and netdevice tracker.
- Inline helpers fetch `rx_handler_data` under RCU/BH/RTNL and manipulate private/VEPA flags.

## Control Flow

- RX paths use `ipvlan_port_get_rcu()` or `_bh()` to find the port from the lower device.
- Address-management paths add, delete, and look up `struct ipvl_addr` entries in hash buckets protected by `addrs_lock` and RCU.
- TX paths call `ipvlan_queue_xmit()` and record stats through `ipvlan_count_rx()`.
- Link creation/deletion/setup are declared for rtnetlink integration through `ipvlan_link_new()`, `ipvlan_link_delete()`, `ipvlan_link_setup()`, and `ipvlan_link_register()`.
- Optional L3S hooks resolve to real functions when `CONFIG_IPVLAN_L3S` is enabled and no-op or `-ENOTSUPP` stubs otherwise.

## Dependencies

- Linux networking headers for `net_device`, `sk_buff`, rtnetlink, routes, IPv4/IPv6 address handling, l3mdev, and netfilter.
- Kernel concurrency primitives including RCU lists, spinlocks, workqueues, per-CPU stats, IDA, and netdevice trackers.
- UAPI link flags such as `IPVLAN_F_PRIVATE` and `IPVLAN_F_VEPA`.

## Integration Points

- Shared by `ipvlan_core.c`, `ipvlan_main.c`, optional `ipvlan_l3s.c`, and `ipvtap.c`.
- Integrates with lower-device RX handlers via `netif_is_ipvlan_port()`.
- Integrates with rtnetlink for creating and deleting ipvlan links.
- Optional L3S integration affects network namespace migration and l3mdev behavior.

## Risks

- `struct ipvl_skb_cb` overlays `skb->cb`; callers must not conflict with other users of control-buffer storage.
- Address hashes and lists mix spinlock and RCU lifetimes, so updates must pair locking with deferred free correctly.
- Per-CPU stats require the sync protocol to avoid torn 64-bit reads.
- Flag helpers mutate `port->flags` directly; callers must ensure appropriate serialization.
- L3S stubs make unsupported configuration look like success for init/cleanup but `ipvlan_l3s_register()` returns `-ENOTSUPP`.

## Test/Build Signals

- Build signals include ipvlan with and without `CONFIG_IPVLAN_L3S` and ipvtap sharing the same header.
- Runtime signals include successful link creation, RX handler registration, address lookup, multicast backlog processing, and per-device stats updates.
- Mode/flag validation should exercise private and VEPA behavior as well as L3S stub paths.
