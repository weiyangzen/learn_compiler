# Research: sources/linux/drivers/net/macvlan.c

## Purpose

`macvlan.c` implements MAC-address-based virtual Ethernet devices over a lower Ethernet device. It handles unicast switching by destination MAC, source-mode delivery by source MAC, multicast/broadcast fanout, passthru behavior, rtnetlink configuration, and lower-device event propagation.

## Important APIs/data structures

- Shared lower state: `struct macvlan_port` stores the lower device, MAC hash table, source-MAC hash table, vlan list, broadcast queue/work, multicast filters, passthru/address-change flags, and lower permanent address.
- Source mode entries: `struct macvlan_source_entry` maps a source MAC address to a `struct macvlan_dev`.
- SKB metadata: `struct macvlan_skb_cb` stores the source macvlan device for deferred broadcast processing.
- RX/TX fast paths: `macvlan_handle_frame()`, `macvlan_queue_xmit()`, and `macvlan_start_xmit()`.
- Device ops: `macvlan_netdev_ops` covers open/stop, MTU, MAC address change, feature negotiation, filters, FDB operations, netpoll, hwtstamp forwarding, stats, VLAN filters, and iflink.
- Link helpers exported to macvtap: `macvlan_common_setup()`, `macvlan_common_newlink()`, `macvlan_dellink()`, and `macvlan_link_register()`.

## Control flow

Creation resolves a required lower `IFLA_LINK`, unwraps nested macvlan to the real lower device, creates a `macvlan_port` and RX handler if needed, validates mode/flags/source address configuration, registers the netdevice, links it as an upper, adds it to the port list, and updates broadcast queue length. Passthru mode is exclusive and inherits the lower device address.

Inbound frames from the lower device enter `macvlan_handle_frame()`. Multicast/broadcast frames may be defragmented, source-forwarded, queued for broadcast work, delivered immediately according to filters, or passed to the lower stack. Unicast frames can be source-forwarded first, then delivered to the passthru device or destination-MAC hash match unless the target is source mode. Successful unicast delivery retargets `skb->dev` and returns `RX_HANDLER_ANOTHER`.

Outbound frames enter `macvlan_start_xmit()`. Bridge-mode unicast to another bridge macvlan is forwarded locally, while bridge multicast is cloned to peer bridge ports before transmission to the lower device. Other traffic is sent with `dev_queue_xmit_accel()` on the lower device. Per-CPU TX stats are updated around the transmit result.

Open programs lower-device unicast/promiscuous/allmulti state or hardware L2 forwarding offload, then hashes the macvlan address. Stop removes filters/offload state and unhashes. Multicast list updates compute per-device and per-port bitmap filters and sync address lists to the lower device.

## Dependencies

This file uses core netdevice, rtnetlink, RCU lists/hlists, per-CPU VLAN stats, workqueues, skb cloning, multicast filters, VLAN filter forwarding, hwtstamp lower-device helpers, netpoll, and optional lower-device L2 forwarding offload callbacks. UAPI attributes come from `<linux/if_link.h>` and `<linux/if_macvlan.h>`.

## Integration points

- Registers `MODULE_ALIAS_RTNL_LINK("macvlan")`.
- Installs `macvlan_handle_frame()` on the lower device through `netdev_rx_handler_register()`.
- Exports common helpers for `macvtap.c`.
- Propagates lower-device carrier, feature, MTU, address, unregister, peer-notification, bonding failover, and IGMP resend events to macvlan devices.
- FDB add/delete supports unicast only for passthru devices and multicast for all devices.

## Risks

- Broadcast/multicast delivery is split between immediate paths and deferred work; queue limits and filter cutoffs can drop traffic under load.
- Passthru mode changes lower-device promiscuity and may temporarily change the lower MAC address; cleanup must restore `perm_addr`.
- Source mode and `MACVLAN_FLAG_NODST` can consume frames based on source MAC, so ordering with destination lookup is important.
- Address uniqueness checks must account for lower-device address, passthru, and address-change state.
- Lower-device unregister tears down all uppers through notifier paths; list and RCU handling must remain consistent.

## Test/build signals

- Build coverage includes macvlan core and optional netpoll sections.
- Runtime tests should create private, VEPA, bridge, passthru, and source-mode devices; verify same-host and external unicast, multicast, broadcast, source MAC filtering, and NODST behavior.
- Link tests should cover lower-device MTU/feature/carrier/address changes, lower unregister cleanup, and nested macvlan creation.
- Stats should reflect RX multicast, RX errors, TX packets/bytes, and TX drops under local and lower-device traffic.
