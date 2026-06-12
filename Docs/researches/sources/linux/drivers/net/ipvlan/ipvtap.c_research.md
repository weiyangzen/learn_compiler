# Research: sources/linux/drivers/net/ipvlan/ipvtap.c

## Purpose

`ipvtap.c` implements the ipvtap rtnetlink device type: an ipvlan-derived virtual network interface with a tap character device front end. It reuses ipvlan link setup and packet behavior while adding `/dev`/sysfs tap queue management for userspace packet I/O.

## Important APIs/data structures

- `struct ipvtap_dev` embeds `struct ipvl_dev vlan` and `struct tap_dev tap`; this lets the netdevice private area satisfy both ipvlan and tap helpers.
- Character-device state: `ipvtap_major`, `ipvtap_cdev`, and `ipvtap_class`.
- Tap callbacks: `ipvtap_count_tx_dropped()`, `ipvtap_count_rx_dropped()`, and `ipvtap_update_features()` bridge tap events into ipvlan stats/features.
- Link operations: `ipvtap_link_ops` uses `kind = "ipvtap"`, `ipvtap_setup()`, `ipvtap_newlink()`, and `ipvtap_dellink()`.
- Netdevice notifier: `ipvtap_device_event()` creates/removes tap device nodes and resizes queues.

## Control flow

Module init creates a tap char device, registers the device class, installs a netdevice notifier, and registers ipvtap rtnetlink operations through `ipvlan_link_register()`. Newlink initializes the tap queue list and callbacks, registers `tap_handle_frame` as the ipvtap device RX handler, then calls `ipvlan_link_new()` to perform normal ipvlan registration. On success, `tap.dev` points to the ipvlan netdevice.

When an ipvtap netdevice registers, the notifier allocates a tap minor, creates a class device named `tap<ifindex>`, and adds a sysfs link from the netdevice. On unregister, it removes the sysfs link, destroys the class device, and frees the minor. Deletion unregisters the tap RX handler, removes queues, and delegates the ipvlan deletion path.

## Dependencies

This file depends on `ipvlan.h`, common tap infrastructure from `<linux/if_tap.h>`, tun/offload definitions, cdev/class APIs, netdevice notifiers, rtnetlink, and net namespace class-device namespace callbacks. It also depends on `ipvlan_main.c` exporting common link helpers.

## Integration points

- Registers as `MODULE_ALIAS_RTNL_LINK("ipvtap")`.
- Uses `ipvlan_link_setup()`, `ipvlan_link_new()`, `ipvlan_link_delete()`, and `ipvlan_link_register()` instead of implementing ipvlan semantics itself.
- Installs `tap_handle_frame` on the ipvtap netdevice, not on the physical lower device.
- Tap callbacks update `ipvl_pcpu_stats` and `ipvl_dev::sfeatures`, which feed ipvlan stats and feature negotiation.

## Risks

- Newlink ordering is constrained: after `ipvlan_link_new()` succeeds, rollback is limited, so all failure-prone tap setup must occur first.
- Notifier failure after `device_create()` but before sysfs link completion can leave partially initialized device-node state if not unwound by unregister paths.
- `tap.minor == 0` is used as a sentinel for failed register notifier setup, so minor allocation semantics must preserve that assumption.
- Feature changes from userspace tap queues propagate into ipvlan feature fixing; incorrect masks can advertise unsupported offloads.

## Test/build signals

- Build requires ipvlan and tap/tun-related kernel support; module alias should allow `ip link add ... type ipvtap`.
- Runtime checks should create/delete ipvtap links, verify `/dev` class device and sysfs `tap<ifindex>` link creation/removal, open tap queues, and check queue resize on `NETDEV_CHANGE_TX_QUEUE_LEN`.
- Packet tests should verify userspace tap RX/TX and ipvlan lower-device forwarding both work.
- Stats tests should check tap drop callbacks update ipvlan drop/error counters.
