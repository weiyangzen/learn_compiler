# Research: sources/linux/drivers/s390/net/qeth_l3_main.c

## Purpose
This file implements the qeth layer 3 discipline. It manages IP address registration, IP address takeover, VIPA/RXIP/HSUID handling, routing mode programming, L3 transmit header construction, multicast and promiscuous mode synchronization, ARP ioctl support, netdevice setup, online/offline transitions, and IPv4/IPv6 address notifiers.

## Important APIs/Data Structures
- `qeth_l3_discipline` exports the L3 discipline callbacks.
- `struct qeth_ipaddr` and `struct qeth_ipato_entry` from `qeth_l3.h` are the central address data structures.
- `card->ip_htable` stores configured unicast/VIPA/RXIP/HSUID addresses; `card->rx_mode_addrs` caches multicast addresses.
- `qeth_l3_netdev_ops` handles IQD L3 devices and `qeth_l3_osa_netdev_ops` handles OSA/OSX L3 devices.
- Public helpers include `qeth_l3_setrouting_v4()`, `qeth_l3_setrouting_v6()`, `qeth_l3_add_ipato_entry()`, `qeth_l3_del_ipato_entry()`, `qeth_l3_update_ipato()`, `qeth_l3_modify_rxip_vipa()`, and `qeth_l3_modify_hsuid()`.

## Control Flow
Address add/delete requests are normalized into `struct qeth_ipaddr` objects and processed under `card->ip_lock`. Adds deduplicate existing addresses, apply IPATO coverage, cache the address in the hash table, and register it with hardware if reachable. Deletes decrement normal-address reference counts and deregister from hardware before removing the entry. Recovery marks addresses for re-add and replays them during online setup.

Online setup programs adapter parameters, starts IPA assists, sets routing, marks soft setup, enables qeth threads, recovers cached IPs, registers or reattaches the netdevice, and schedules NAPI when appropriate. Offline setup disables threads, drains multicast cache, disables sniffer diagnostics if needed, and marks cached IPs for re-registration. Transmit uses cast-type detection, next-hop lookup, VLAN handling, checksum/TSO fixups, and `qeth_l3_fill_header()` to build qeth L3 headers before handing packets to the qeth core transmit path.

The receive-mode worker rebuilds multicast address state from the netdevice and VLAN devices, then registers or deregisters multicast entries. ARP private ioctls set ARP entry limits, query ARP cache data into a user buffer, add/remove ARP entries, or flush the ARP cache. IPv4 address notifier events are handled synchronously; IPv6 address notifier events are queued to `card->cmd_wq` before modifying address state.

## Dependencies
The file depends on Linux IPv4, IPv6, multicast, ARP, VLAN, neighbour, netdevice, notifier, workqueue, and skb APIs. It depends on qeth core helpers for IPA command allocation/submission, SETASS parameters, QDIO transmit, feature flags, queue selection, recovery state, and diagnostic assist commands. It uses `qeth_l3.h` for address structures and public declarations.

## Integration Points
The exported discipline plugs into qeth core. Netdevice operations connect to the Linux network stack for open/stop, transmit, feature checks, ioctls, RX mode, neighbour setup, and queue selection. Sysfs in `qeth_l3_sys.c` calls the public routing, IPATO, VIPA/RXIP, and HSUID helpers. Inet address notifier registration lets normal IP address changes drive hardware registration. ARP private ioctls expose adapter ARP management to privileged user space.

## Risks
Address state is shared across sysfs, notifiers, multicast work, recovery, and hardware command completion, so locking and dispatch flags are critical. Incorrect IPATO matching can change takeover behavior for normal addresses. L3 transmit header construction is sensitive to protocol, VLAN, IQD/OSA differences, checksum offload, and next-hop resolution. ARP query copies adapter data into a user-provided buffer and must carefully track offsets and sizes. Sniffer mode changes packet admission rules and disables some normal address programming.

## Test/Build Signals
Build signals include successful module compilation and registration of the L3 discipline plus IPv4/IPv6 notifiers. Runtime checks include netdevice registration for OSA/OSX/IQD, IPv4 and IPv6 address add/delete events causing hardware registration, sysfs VIPA/RXIP/IPATO operations, routing mode changes, multicast list synchronization, ARP private ioctl behavior, IQD sniffer and AF_IUCV packet handling, L3 transmit with VLAN/checksum/TSO, and online/offline recovery preserving cached IP state.
