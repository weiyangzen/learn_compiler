# Research: sources/linux/include/linux/netdevice.h

## Purpose
`netdevice.h` is the central Linux networking device interface header. It defines the core `struct net_device`, transmit and receive queue state, NAPI scheduling objects, driver operation tables, packet type registration, notifier payloads, statistics helpers, reference helpers, and many inline wrappers used by drivers and protocol code.

## Important APIs/Data Structures
- `struct net_device` is the main network-interface object. It holds device identity, namespace membership, MTU and header sizing, feature masks, queue arrays, protocol-private pointers, XDP/BPF state, NAPI configuration, address lists, sysfs/device-model state, carrier/operstate fields, and driver operation pointers.
- `struct net_device_ops` is the primary driver callback table, including lifecycle (`ndo_init`, `ndo_open`, `ndo_stop`, `ndo_uninit`), transmit (`ndo_start_xmit`, `ndo_select_queue`, `ndo_tx_timeout`), address/MTU/ioctl hooks, VLAN and SR-IOV hooks, traffic-control offload, XDP, tunnel, timestamping, and forwarding helpers.
- `struct napi_struct`, `struct napi_config`, `struct gro_node`, and `enum gro_result` describe NAPI polling, busy-poll/threaded modes, GRO aggregation lists, and receive aggregation results.
- `struct netdev_queue` carries per-TX-queue state: qdisc pointers, BQL dynamic queue limits, queue stop/frozen bits, transmit lock ownership, subordinate device, optional XSK pool, and NAPI association.
- `struct net_device_stats`, `struct net_device_core_stats`, and per-CPU stats structures support legacy and modern packet/byte/drop accounting.
- Addressing structures such as `struct netdev_hw_addr`, `struct netdev_hw_addr_list`, and helpers for unicast/multicast/device address sync expose common hardware-address list handling.

## Control Flow
Drivers allocate and initialize a `net_device`, set `netdev_ops` and related ops tables, register it with `register_netdevice()` or `register_netdev()`, and then the networking core calls the driver callbacks during open, close, transmit, configuration, and teardown. Transmit paths commonly enter through `dev_queue_xmit()`, which wraps `__dev_queue_xmit()`, selects a queue, interacts with qdisc state, and eventually reaches `ndo_start_xmit`; `dev_direct_xmit()` calls the direct transmit path and frees an unconsumed skb when `dev_xmit_complete()` says the result did not consume it. Receive paths attach NAPI contexts with `netif_napi_add*()`, schedule work with `napi_schedule()` or `napi_schedule_irqoff()`, and complete with `napi_complete_done()`. Queue flow control is managed through `netif_stop_queue()`, `netif_wake_queue()`, all-queue variants, BQL helpers such as `netdev_tx_sent_queue()`, and queue-state predicates.

## Dependencies
The header depends heavily on generic kernel infrastructure: timers, atomics, percpu storage, RCU lists, workqueues, dynamic queue limits, namespaces, cacheline annotations, netdev feature masks, neighbour handling, tracking/debug helpers, and UAPI headers for interface, bonding, packet classifier, and netdev constants. It includes `linux/netdevice_xmit.h`, tying per-task/per-CPU transmit recursion and `xmit_more` state into `struct net_device` helpers.

## Integration Points
This file integrates device drivers with the networking stack, qdisc layer, NAPI softirq/threaded polling, netfilter ingress/egress hooks, XDP/BPF, ethtool, rtnetlink, sysfs, protocol packet handlers, bonding/bridge/team/OVS/L3-master abstractions, VLAN/MPLS/MCTP/DSA protocol attachments, notifier chains, and namespace device lists. Its exported function declarations are implemented across the network core and consumed by almost every network driver.

## Risks
The structure layout is performance-sensitive and cacheline-organized, so field additions can regress fast paths. Many helpers rely on specific lock domains: RTNL, `netdev_lock`, per-queue transmit locks, RCU read sections, or driver-private serialization. Queue state bit updates pair with memory barriers used by watchdog and BQL paths. Reference management mixes classic `dev_hold()`/`dev_put()` style helpers, tracking-aware helpers, and optional per-CPU refcounts, so mismatches can cause leaks or use-after-free. Conditional feature blocks mean build coverage must include multiple networking configurations.

## Test/Build Signals
Useful signals include building `include/linux/netdevice.h` consumers under broad networking configs, especially `CONFIG_NET_SCHED`, `CONFIG_BQL`, `CONFIG_XDP_SOCKETS`, `CONFIG_NETFILTER_INGRESS`, `CONFIG_NETFILTER_EGRESS`, `CONFIG_PREEMPT_RT`, and protocol-specific options. Runtime coverage should exercise device registration, open/close, queue stop/wake, NAPI add/schedule/delete, skb transmit through qdisc and direct paths, address list sync, and stats reads. Warnings from sparse, lockdep, KCSAN, or refcount tracking are high-value signals for this header's contracts.
