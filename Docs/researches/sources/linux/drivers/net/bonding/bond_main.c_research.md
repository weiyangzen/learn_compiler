# Research: sources/linux/drivers/net/bonding/bond_main.c

## Purpose

`bond_main.c` is the central implementation of the Linux Ethernet bonding driver. It defines module parameters, initializes default bonding parameters, creates and destroys bond netdevices, handles slave attach/release, routes receive and transmit traffic across slaves, monitors link health, reacts to netdevice notifier events, exposes ioctl/netdevice operations, and coordinates optional features such as 802.3ad, ALB/TLB, XDP, netpoll, hardware timestamping, and XFRM/IPsec offload.

The file provides the core runtime behavior for all bonding modes: round-robin, active-backup, XOR, broadcast, 802.3ad, transmit load balancing, and adaptive load balancing. Other bonding files supply mode-specific helpers, option parsing, sysfs/proc/debugfs, and netlink registration, but this file binds those pieces into a functioning netdevice driver.

## Important APIs and Data Structures

- Module parameters: `max_bonds`, `tx_queues`, `mode`, `miimon`, `arp_interval`, `arp_ip_target`, `primary`, `primary_reselect`, `lacp_rate`, `ad_select`, `xmit_hash_policy`, `fail_over_mac`, `all_slaves_active`, `resend_igmp`, `packets_per_slave`, and `lp_interval`. `bond_check_params()` validates and folds them into `bonding_defaults`.
- `struct bonding`: private data behind each bond netdevice. This file uses fields such as `dev`, `params`, `wq`, `curr_active_slave`, `primary_slave`, `current_arp_slave`, `usable_slaves`, `all_slaves`, `slave_cnt`, `recv_probe`, `rr_tx_counter`, `stats_lock`, `bond_stats`, XDP program state, and optional IPsec state.
- `struct slave`: per-lower-device state. Important fields include `dev`, `bond`, `link`, `link_new_state`, `delay`, `speed`, `duplex`, `last_rx`, `last_tx`, `last_link_up`, `target_last_arp_rx[]`, `queue_id`, `prio`, `perm_hwaddr`, `original_mtu`, and optional 802.3ad metadata.
- `struct bond_up_slave`: RCU-published arrays of usable/all slaves used by hash and broadcast transmit paths.
- `bond_netdev_ops`: the netdevice operation table, including init/uninit, open/stop, transmit, ioctl, MTU/MAC changes, VLAN propagation, slave add/delete, stats, XDP, lower-device selection, and hardware timestamp callbacks.
- `bond_ethtool_ops`: exposes driver info, carrier state, aggregate link settings, and timestamping information.
- `bond_net_ops`: per-network-namespace lifecycle callbacks for proc/sysfs setup and bond cleanup.
- `bond_netdev_notifier`: handles master and slave netdevice events.

Important exported or shared functions include `bond_mode_name()`, `bond_dev_queue_xmit()`, `bond_set_carrier()`, `bond_slave_link_status()`, `bond_change_active_slave()`, `bond_select_active_slave()`, `bond_enslave()`, `bond_release()`, `bond_xmit_hash()`, `bond_work_init_all()`, `bond_work_cancel_all()`, `bond_update_slave_arr()`, `bond_setup()`, `bond_create()`, and `bond_get_num_tx_queues()`.

## Control Flow

Module initialization starts in `bonding_init()`. It validates module parameters with `bond_check_params()`, creates debugfs state, registers per-netns operations, registers rtnetlink bond support through `bond_netlink_init()`, optionally creates `max_bonds` devices in `init_net`, initializes the flow dissector used for hashing, and registers the netdevice notifier. `bonding_exit()` reverses the registrations.

Per-network-namespace setup runs through `bond_net_init()`, which creates proc and sysfs support and initializes the namespace `bond_net` list. Namespace teardown first removes sysfs controls, then unregisters remaining bond devices under RTNL, and finally destroys proc state.

Device allocation uses `bond_create()` or rtnetlink creation. `bond_setup()` configures the netdevice as a master Ethernet device, attaches `bond_netdev_ops` and `bond_ethtool_ops`, sets bonding private flags, initializes optional XFRM offload support, marks the device netns-immutable, and advertises feature capabilities. `bond_init()` allocates the ordered workqueue, initializes stats and lockdep classes, links the bond into the namespace list, prepares sysfs, registers debugfs, and ensures the device has a valid address.

Slave attach is handled by `bond_enslave()`. The function validates that the lower device can be enslaved, rejects busy/up/self/master-incompatible devices, handles VLAN-challenged and non-Ethernet constraints, adjusts the bond type for the first non-Ethernet slave, allocates a `struct slave`, aligns MTU and MAC address policy, opens the slave, initializes ALB/TLB if needed, syncs VLAN ids, determines initial link state, records primary selection, performs mode-specific activation or 802.3ad binding, enables netpoll if needed, registers the RX handler, links the lower device to the master, creates slave sysfs, propagates multicast/promisc/allmulti state, updates carrier and RCU slave arrays, propagates XDP programs, updates XDP feature flags, and queues a slave event. The error path unwinds each stage in reverse.

Slave release is handled by `__bond_release_one()` and the public `bond_release()`. Release disables slave activity, removes sysfs, folds stats, unloads XDP, unregisters the RX handler, unbinds 802.3ad, unlinks upper/lower relationship, refreshes transmit arrays, clears active/current/primary pointers, removes neighbor multicast addresses, deinitializes ALB state, selects a new active slave when needed, updates carrier/features, removes VLANs and multicast/promisc state, disables netpoll, closes the slave, restores MAC and MTU, clears bonding flags, updates XDP features, and drops the slave kobject. `bond_release_and_destroy()` also unregisters the bond when the last slave leaves in destroy contexts.

Device open (`bond_open()`) allocates the round-robin per-CPU counter if required, resets slave active/inactive flags, initializes ALB/TLB, starts MII or ARP monitor work, starts the 802.3ad state machine and LACP multicast reception when needed, enables neighbor broadcast static key for 802.3ad, and builds hash transmit arrays. Device close cancels all work, clears peer notification and RX probe state, waits for in-flight RX, deinitializes ALB/TLB, disables static keys, and flushes hardware address lists from active or all slaves.

Receive handling is installed per slave with `netdev_rx_handler_register()`. `bond_handle_frame()` runs optional mode/monitor probe logic (`recv_probe`), suppresses duplicate delivery from inactive slaves except for link-local traffic, retargets accepted packets to the bond master, and adjusts ALB bridge host packets to the bond MAC when needed.

Transmit handling enters at `bond_start_xmit()`, which protects the mode-specific path with RCU and drops if no slaves exist. `__bond_start_xmit()` first honors queue-id override and TLS device-offload routing, then dispatches by mode:

- round-robin chooses by per-CPU counter and `packets_per_slave`, with IGMP pinned to the current active slave when possible.
- active-backup sends through `curr_active_slave`.
- 802.3ad and XOR use `bond_xmit_hash()` and the RCU `usable_slaves` array; selected neighbor packets may broadcast in 802.3ad.
- broadcast clones the skb to all eligible slaves.
- ALB/TLB delegate to mode-specific helpers.

Hashing is centralized in `__bond_xmit_hash()`, which supports layer2, layer2+3, layer3+4, encapsulated variants using the flow dissector, and vlan+srcmac. XDP transmit uses a parallel subset of round-robin, active-backup, XOR, and 802.3ad selection and propagates loaded XDP programs to slaves through `bond_xdp_set()`.

Link monitoring has two major paths. MII monitoring uses `bond_mii_monitor()`, which inspects carrier/speed/duplex under RCU, then commits link state transitions under RTNL in `bond_miimon_commit()`, including mode-specific 802.3ad/ALB updates and failover. ARP/NS monitoring uses `bond_arp_monitor()` to choose active-backup or load-balance logic. The ARP path sends VLAN-aware ARP probes and IPv6 neighbor solicitations, validates received ARP/NA traffic through the RX probe, updates per-target receive timestamps, and transitions slaves up/down based on `arp_interval`, `missed_max`, active state, and current probe candidate.

Active slave selection is shared by failover paths. `bond_choose_primary_or_current()` respects configured primary, high-priority slaves, and `primary_reselect`; `bond_find_best_slave()` falls back to first up or best backing-up slave; `bond_change_active_slave()` swaps hardware address state, handles fail-over MAC policy, updates ALB/active-backup flags, notifies `NETDEV_BONDING_FAILOVER`, migrates IPsec offload state, and schedules IGMP resend. `bond_select_active_slave()` applies the best candidate and updates carrier.

Notifier handling in `bond_netdev_event()` splits master events and slave events. Master name/register/unregister events maintain proc/debug state and flush XFRM state. Slave unregister releases the slave, up/change/down events refresh speed/duplex and transmit arrays, name changes update primary selection, feature changes recompute upper features, IGMP resend propagates to the master, and XDP feature changes refresh bond XDP capabilities.

## Dependencies

This file sits on top of core Linux networking APIs: netdevice registration and operations, rtnl locking, RCU, workqueues, notifier chains, VLAN, ARP, IPv6 neighbor discovery, flow dissector, ethtool, XDP/BPF, TLS device offload, netpoll, XFRM offload, proc/sysfs/debugfs hooks, and per-network-namespace operations.

Important bonding-internal dependencies include:

- `<net/bonding.h>` for core structures, mode checks, slave iterators, state helpers, and option ids.
- `<net/bond_3ad.h>` for 802.3ad state machine, aggregator selection, link-change handling, stats, and LACP receive.
- `<net/bond_alb.h>` for ALB/TLB initialization, monitor, slave selection, MAC handling, and transmit.
- Bond option helpers such as `bond_opt_parse()`, `bond_opt_get()`, `bond_opt_get_val()`, and `__bond_opt_set_notify()`.
- Sysfs/proc/debugfs helpers such as `bond_prepare_sysfs_group()`, `bond_create_sysfs()`, `bond_destroy_sysfs()`, `bond_create_proc_entry()`, `bond_remove_proc_entry()`, and debug registration helpers.
- `bond_link_ops` and `bond_netlink_init()/bond_netlink_fini()` from the netlink integration file.

## Integration Points

The primary integration surface is the kernel netdevice layer. `bond_netdev_ops` lets generic networking call into bonding for open/stop, xmit, stats, ioctl, MTU/MAC changes, VLAN operations, lower-device selection, XDP, and timestamping. The rtnetlink layer integrates through `bond_link_ops`, while legacy user space still reaches bonding through `ndo_siocbond` and private ioctl compatibility commands.

Slave devices are integrated as lower/upper devices with `netdev_master_upper_dev_link()`, an RX handler, synchronized VLAN/multicast/unicast state, propagated MTU/MAC settings, and lower-state notifications. Switchdev and other consumers see LAG transmit type/hash metadata via `netdev_lag_upper_info`.

Mode-specific subsystems integrate tightly: 802.3ad gets LACP receive, multicast address installation, state-machine work, active aggregator arrays, and carrier logic; ALB/TLB get monitor work and mode-specific transmit selection; active-backup gets failover notification, peer notification, fail-over MAC behavior, and XFRM offload migration.

Optional kernel features hook in through config guards. XFRM offload is exposed through `bond_xfrmdev_ops` for active-backup; XDP support is limited by `bond_xdp_check()` and slave capabilities; TLS device offload preserves the lower TLS netdevice route; netpoll adds polling and deadlock avoidance; IPv6 enables NS/NA monitoring targets.

## Risks

- Concurrency is subtle. The file mixes RTNL, RCU, workqueues, notifier contexts, spinlocks, static keys, and per-CPU counters. Many helpers state locking expectations implicitly through iterator choice or `ASSERT_RTNL()`.
- Slave attach/release has long staged error and cleanup paths. Missing an unwind step can leave RX handlers, upper links, VLAN ids, XDP programs, MAC/MTU changes, sysfs objects, or RCU pointers inconsistent.
- Link monitoring can oscillate if timing windows, `missed_max`, ARP/NS validation, carrier state, or switch forwarding behavior are changed without considering both active-backup and load-balancing monitor paths.
- MAC address policy is mode-dependent. `fail_over_mac`, non-Ethernet slaves, first-slave address inheritance, active swaps, and release restoration are coupled to user-visible connectivity and duplicate-address avoidance.
- Hash transmit arrays are RCU-published control-path snapshots. Allocation failure or stale arrays during release are handled specially by `bond_skip_slave()`; changes here can route traffic to unusable or removed slaves.
- Optional feature propagation is all-or-nothing in several paths. XDP and MTU/MAC changes unwind across previously updated slaves; incomplete rollback risks mixed slave state.
- Some behavior depends on external mode helpers. Changes in 802.3ad or ALB/TLB helper contracts can break assumptions in carrier setting, link-change callbacks, active selection, or transmit selection.
- Netdevice notifier recursion is guarded with `bond->notifier_ctx` for feature changes. New notifier-triggered operations need similar care to avoid loops.

## Test and Build Signals

Build signals include successful compilation across configurations with and without `CONFIG_XFRM_OFFLOAD`, `CONFIG_IPV6`, `CONFIG_NET_POLL_CONTROLLER`, `CONFIG_TLS_DEVICE`, `CONFIG_SYSFS`, and lockdep. Missing symbols from bond option, sysfs/proc/debugfs, 802.3ad, or ALB/TLB files are important integration failures.

Runtime test signals should cover:

- Creating and destroying bonds via module defaults, rtnetlink, and legacy ioctl paths.
- Enslaving and releasing devices, including failure paths for busy/up devices, mismatched device types, VLAN-challenged devices, unsupported MAC setting, XDP-incompatible slaves, and MTU/MAC rollback.
- Opening and closing bonds in each mode and verifying delayed work starts/stops without RTNL deadlocks.
- MII monitoring transitions with updelay/downdelay, speed/duplex changes, carrier updates, and failover.
- ARP/IPv6 NS monitoring with valid/invalid targets, VLAN-stacked routes, active-backup probing, load-balance probing, and receive validation.
- Transmit behavior for round-robin, active-backup, XOR, 802.3ad, broadcast, ALB, and TLB, including queue-id override, IGMP handling, neighbor broadcast, and no-slave drops.
- XDP program attach/detach and XDP transmit across supported and unsupported modes/slaves.
- Netdevice event handling for slave unregister, rename, feature changes, XDP feature changes, and master rename/unregister.
- Stats folding across slave resets, ethtool link settings, timestamping delegation, and hardware timestamp flag propagation.
