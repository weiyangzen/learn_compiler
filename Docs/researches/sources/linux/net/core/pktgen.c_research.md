# Research: sources/linux/net/core/pktgen.c

## Purpose
`pktgen.c` implements the kernel packet generator module. It creates one kernel thread per online CPU in each network namespace and exposes `/proc/net/pktgen/` controls for configuring devices, generating IPv4/IPv6 UDP traffic, optional VLAN/MPLS/IPsec headers, queue selection, packet size mixes, bursts, and transmit modes.

## Important APIs/Data Structures
- `struct pktgen_net` stores per-netns proc directory state, thread list, and exit flag.
- `struct pktgen_thread` owns one CPU-bound `kpktgend_*` thread, an RCU-protected device list, wait queue, control flags, and result string.
- `struct pktgen_dev` is the large mutable per-output-device configuration and runtime state object, including packet ranges, flags, skb reuse, queues, counters, flow state, XFRM data, and proc entry.
- `enum pkt_flags` and `F_*` bits configure IPv6, randomization, checksum, MPLS, queue map, IPsec, VLAN, NUMA node, and SKB sharing behavior.
- `/proc/net/pktgen/pgctrl` accepts `start`, `stop`, and `reset`.
- Per-thread proc files accept `add_device` and `rem_device_all`.
- Per-device proc files accept the main configuration commands parsed by `pktgen_if_write()`.
- `pktgen_xmit()` is the main transmit engine.

## Control Flow
Module init registers pernet operations and a netdevice notifier. Per-netns init creates `/proc/net/pktgen`, a `pgctrl` file, and one `kpktgend_N` thread per online CPU. A user adds devices through a thread proc file; this allocates `pktgen_dev`, validates and references the netdevice, creates a device proc file, and links it into the thread's RCU list.

Device proc writes parse one command name and value from user memory and mutate the `pktgen_dev` state. Configuration covers packet sizes or IMIX weights, delay or rate, UDP ports, clone/burst/shared behavior, IP/MAC ranges, IPv6 addresses, flags, flows, queue mapping, MPLS labels, VLAN/SVLAN tags, TOS/traffic class, skb priority, xmit mode, NUMA node, and counter clearing.

Starting a run calls `pktgen_setup_inject()` for each device, derives defaults from the netdevice, clamps queue-map ranges, initializes source/destination state, clears counters, sets packet overhead, and marks devices running. Each CPU thread chooses the running device with the earliest `next_tx`, calls `pktgen_xmit()`, and handles posted stop/run/remove controls.

Transmit builds or reuses an SKB, optionally delays with `spin()`, and sends through one of three modes: `netif_receive_skb()` injection, `dev_queue_xmit()` through qdisc, or direct `netdev_start_xmit()` with hard TX queue locking. Packet builders fill Ethernet, optional MPLS/VLAN/SVLAN, IPv4 or IPv6, UDP, checksums, pktgen payload header, fragments, timestamps, and optional XFRM output.

## Dependencies
The file depends on procfs, kthreads, pernet operations, netdevice notifier events, RCU list traversal, netdevice references, qdisc and hard-start transmit APIs, IPv4/IPv6/UDP checksum helpers, VLAN/MPLS definitions, XFRM when enabled, hrtimers, NUMA allocation, SKB fragment APIs, and capability checks (`CAP_NET_ADMIN`).

## Integration Points
Users interact through `/proc/net/pktgen`. Netdevice unregister events mark devices for removal, while rename events recreate device proc entries under the new name. The module integrates with network namespaces through `register_pernet_subsys()`, with transmit queues through queue mapping and hard TX locks, with receive testing through `netif_receive_skb()`, and optionally with IPsec SAs through XFRM state lookups.

## Risks
The command interface mutates runtime state from procfs while CPU threads transmit, so only selected values use `READ_ONCE()` and shared-SKB constraints must be respected. SKB sharing, burst, clone count, and receive-mode reuse have delicate refcount rules. Direct xmit bypasses much of the normal stack and relies on correct queue lock handling. Device removal is asynchronous through thread control flags and bounded waits. IPsec support caches XFRM state per flow and must release it during device removal. Input parsing is ad hoc and many fields require manual range validation.

## Test/Build Signals
Build signals include module parameters, module init/exit, optional `CONFIG_XFRM`, and pernet registration. Runtime signals include creation of `/proc/net/pktgen/pgctrl` and `kpktgend_*` files, successful `add_device`, visible per-device `Result` strings, correct stop/reset behavior, no warnings from SKB refcount sharing paths, netdevice unregister cleanup, and measured pps/bps output in `show_results()`.
