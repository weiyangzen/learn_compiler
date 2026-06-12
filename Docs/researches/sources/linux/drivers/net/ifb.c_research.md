# Research: sources/linux/drivers/net/ifb.c

## Purpose
Intermediate Functional Block network device driver. IFB devices receive redirected packets, queue them, and reinject them so ingress traffic can be shaped with qdiscs and policy normally associated with egress paths.

## Important APIs/Data Structures
- `struct ifb_q_private` is per-TX-queue state: tasklet, queue index, receive and transmit skb queues, and per-queue RX/TX counters.
- `struct ifb_dev_private` points to the per-queue private array.
- `struct ifb_q_stats` uses `u64_stats_t` and `u64_stats_sync` for lockless 64-bit packet/byte accounting.
- `ifb_netdev_ops`, `ifb_ethtool_ops`, and `ifb_link_ops` bind the driver to netdev, ethtool, and rtnetlink creation paths.

## Control Flow
Module init registers the rtnetlink link type and creates `numifbs` legacy devices in the initial network namespace. Each device allocates per-queue private state in `ndo_init`. `ifb_xmit()` accepts only redirected packets with a valid ingress ifindex, accounts RX stats, queues the skb, and schedules the queue tasklet. The tasklet moves receive queue entries into transmit processing, prevents classification/egress recursion, resolves the original ingress device, and reinjects through `dev_queue_xmit()` or `netif_receive_skb()` depending on ingress origin.

## Dependencies
- Core netdevice, rtnetlink, ethtool stats, tasklets, skb queues, RCU device lookup, netfilter egress skip helpers, and optional `CONFIG_NET_CLS_ACT`.
- Userspace typically feeds IFB via tc mirred redirect/mirror actions.

## Integration Points
- Registers rtnl link kind `ifb` and module alias `rtnl-link-ifb`.
- Supports dynamically created IFB devices through `ip link add ... type ifb` and legacy module-created `ifb%d` devices.
- Exposes per-queue RX/TX packet and byte counters through ethtool stats plus aggregate netdev stats.

## Risks
- Reinjection must skip tc and netfilter egress classification to avoid redirect loops.
- Queue backpressure depends on tasklet completion clearing `tasklet_pending` and waking stopped TX queues; changes can cause queue stalls or unbounded queueing.
- Packet reinjection relies on `skb_iif` resolving to a live device under RCU; missing devices drop packets and increment TX drops.
- The driver intentionally uses zero min/max MTU and broad offload flags; feature changes can affect tc shaping workloads.

## Test/Build Signals
- Build with IFB and relevant netfilter/classifier options enabled.
- Runtime signals include `rtnl_link_register()` success, creation of `ifb` devices, tc redirect into IFB, packets leaving through the original target path, queue wake/stop behavior under load, and accurate ethtool per-queue counters.
