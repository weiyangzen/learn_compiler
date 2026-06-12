# Research: sources/linux/drivers/net/loopback.c

## Purpose

`loopback.c` implements the per-network-namespace loopback netdevice and the global blackhole netdevice used for expired dst entries. The loopback path reinjects transmitted packets into receive processing, while the blackhole device discards packets safely.

## Important APIs/data structures

- Exported global: `struct net_device *blackhole_netdev`.
- TX path: `loopback_xmit()` timestamps, clears timestamps, orphans the skb, forces dst refcounting, converts Ethernet type with `eth_type_trans()`, and calls `__netif_rx()`.
- Statistics: `dev_lstats_read()` exports aggregation of `dev->lstats`; `loopback_get_stats64()` mirrors packet/byte counts as both RX and TX.
- Setup helper: `gen_lo_setup()` configures common loopback-like device fields, features, stats type, and destructor.
- Pernet registration: `loopback_net_ops.init = loopback_net_init`.
- Blackhole operations: `blackhole_netdev_xmit()`, `blackhole_neigh_construct()`, and `blackhole_neigh_output()`.

## Control flow

For each net namespace, `loopback_net_init()` allocates a device named `lo`, sets its namespace, registers it, verifies it has `LOOPBACK_IFINDEX`, and stores it in `net->loopback_dev`. If init-net loopback registration fails, the kernel panics because networking cannot function correctly without it.

Loopback transmit is intentionally simple: outgoing skbs are converted to inbound packets and queued to receive processing. Successful enqueue updates per-CPU lightweight stats. The loopback device is marked no-queue, live-address-change capable, namespace immutable, and keeps dst entries.

The blackhole device is initialized once at boot through `device_initcall()`. It uses a loopback-like setup with minimal MTU, initializes and activates its qdisc manually under the init-net RTNL lock, marks itself up/running, and drops all transmit and neighbor-output skbs.

## Dependencies

This file uses core netdevice APIs, per-net operations, skb helpers, ethtool timestamp info, per-CPU lightweight stats with `u64_stats_sync`, qdisc initialization, neighbor output hooks, and Ethernet header helpers. It is tied to net namespace initialization from `net/core/dev.c`.

## Integration points

- `loopback_net_ops` is registered externally from core networking init.
- `dev_lstats_read()` is exported for other code that needs lightweight stats aggregation.
- `blackhole_netdev` is exported for dst/gateway code that needs a safe sink for invalidated routes.
- The loopback netdevice uses standard Ethernet header ops despite `ARPHRD_LOOPBACK` type to satisfy stack expectations.

## Risks

- Loopback receive reinjection assumes bottom halves are disabled by callers and relies on higher layers for non-reentrancy.
- `skb_dst_force()` is required before `__netif_rx()`; omitting it could leave an unrefcounted dst on a queued skb.
- Init-net loopback failure is fatal by design.
- Blackhole transmit logs a rate-limited warning; excessive unexpected blackhole traffic can indicate route lifetime bugs elsewhere.

## Test/build signals

- Build coverage is core networking, not an optional driver module.
- Runtime signals include presence of `lo` in every net namespace with ifindex `1`, working local TCP/UDP/ICMP traffic, and symmetric RX/TX loopback stats.
- Namespace tests should create/delete netns instances and verify loopback creation and cleanup.
- Blackhole behavior is usually tested indirectly through route invalidation paths; packets should be dropped without crashes or leaks.
