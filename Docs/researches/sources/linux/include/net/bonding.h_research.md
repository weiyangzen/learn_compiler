# Research: sources/linux/include/net/bonding.h

## Purpose

This is the central bonding driver header. It defines bond and slave core state, common iteration and logging macros, mode predicates, inline state transitions, monitoring helpers, and exported functions used across bonding implementation files.

## Important APIs/data structures

- Slave-list helpers include `bond_slave_list()`, `bond_has_slaves()`, `bond_first_slave()`, `bond_last_slave()`, `bond_first_slave_rcu()`, `bond_for_each_slave()`, and `bond_for_each_slave_rcu()`.
- `struct bond_params` stores all user-configurable mode, monitoring, failover, ARP/NS, LACP, ALB/TLB, queue, priority, and actor settings.
- `struct slave` represents an enslaved netdevice with backpointer to the bond, link timing, ARP receive timestamps, active/backup/inactive/RX-disabled notification flags, speed/duplex, queue id, permanent hardware address, priority, 802.3ad and TLB/ALB state, optional netpoll state, sysfs object, and stats.
- `struct bonding` represents the master bond: active/current/primary slave RCU pointers, usable/all slave arrays, mode locks, stats, proc/debug state, work items, 802.3ad/ALB state, parameters, optional IPsec offload list, and XDP program pointer.
- Inline predicates such as `bond_is_lb()`, `bond_needs_speed_duplex()`, `bond_mode_can_use_xmit_hash()`, `bond_mode_uses_xmit_hash()`, `bond_mode_uses_arp()`, and `bond_uses_primary()` centralize mode behavior.
- Inline state helpers manage active/backup state, inactive/RX-disabled flags, link state proposal/commit, last RX/TX timestamps, ARP/NS target validation, MAC lookup, and transmit drops.
- Exported functions cover enslave/release, transmit hashing, carrier and active-slave selection, sysfs/proc/debugfs, netlink, XDP checks, work initialization/cancelation, and slave array updates.

## Control flow

Bond device setup starts with `bond_setup()` and configuration through netlink/sysfs option paths. Slaves are attached with `bond_enslave()` and detached with `bond_release()`. Periodic work items in `struct bonding` drive MII, ARP, ALB, 802.3ad, multicast, slave-array, and peer-notification maintenance. Transmit paths choose slaves using mode-specific logic and `bond_xmit_hash()`, then send via `bond_dev_queue_xmit()` or drop with `bond_tx_drop()`. Link state changes are proposed and committed with `bond_propose_link_state()`, `bond_commit_link_state()`, and notification helpers.

## Dependencies

The header includes kernel timer, procfs, bonding UAPI, CPU mask, IPv6, netpoll, inetdevice, etherdevice, reciprocal division, link, and networking headers. It includes the mode-specific bonding headers `bond_3ad.h`, `bond_alb.h`, and `bond_options.h`, plus IPv6 address configuration helpers. Conditional sections depend on `CONFIG_NET_POLL_CONTROLLER`, `CONFIG_PROC_FS`, `CONFIG_DEBUG_FS`, `CONFIG_XFRM_OFFLOAD`, and `CONFIG_IPV6`.

## Integration points

This header is the shared contract for bonding main code, netlink, sysfs, procfs, debugfs, 802.3ad, ALB/TLB, XDP, netpoll, and optional IPsec offload integration. It connects generic `net_device` lower-adjacency APIs to bonding's `struct slave` objects and exposes global integration objects such as `bond_link_ops`, `slave_sysfs_ops`, `bond_net_id`, and `lacpdu_mcast_addr`.

## Risks

Locking is a primary risk: comments require RCU for reads or RTNL for writes to the slave list, while `mode_lock` protects mode-specific state for 802.3ad and ALB/TLB. Several helpers assume valid slave pointers; misuse outside the expected locking and membership context can dereference invalid state. Notification deferral uses `should_notify` and `should_notify_link` toggles, so incorrect notify arguments can suppress or duplicate events. Mode predicates must stay aligned with UAPI bonding mode values.

## Test/build signals

Builds should cover the major conditional configurations: procfs on/off, netpoll on/off, IPv6 on/off, debugfs, XFRM offload, and XDP. Functional tests should exercise enslave/release, active-backup failover, ARP and NS monitor targets, link-state notification deferral, hash-based transmit modes, ALB/TLB and 802.3ad mode transitions, sysfs/proc/netlink registration, and slave array RCU update behavior.
