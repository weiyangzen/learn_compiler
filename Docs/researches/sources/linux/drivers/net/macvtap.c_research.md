# Research: sources/linux/drivers/net/macvtap.c

## Purpose

`macvtap.c` implements the macvtap rtnetlink link type: a macvlan-backed virtual Ethernet interface with tap character-device queues for userspace packet I/O. It reuses macvlan switching semantics and adds tap queue/device-node management.

## Important APIs/data structures

- `struct macvtap_dev` embeds `struct macvlan_dev vlan` and `struct tap_dev tap`.
- Character-device/class state: `macvtap_major`, `macvtap_cdev`, and `macvtap_class`.
- Tap callbacks: `macvtap_count_tx_dropped()`, `macvtap_count_rx_dropped()`, and `macvtap_update_features()`.
- Link ops: `macvtap_link_ops` with `kind = "macvtap"`, setup, newlink, dellink, get-link-net, and private size.
- Notifier: `macvtap_device_event()` creates/removes `tap<ifindex>` class devices and resizes tap queues.

## Control flow

Module init creates the tap cdev, registers the macvtap class, registers a netdevice notifier, then registers rtnetlink operations through `macvlan_link_register()`. Newlink initializes tap queues and callbacks, registers `tap_handle_frame` as the macvtap device RX handler, and delegates macvlan setup to `macvlan_common_newlink()`. Delete unregisters the tap handler, deletes tap queues, and calls `macvlan_dellink()`.

When a macvtap netdevice registers, the notifier allocates a minor number, creates a device node named `tap<ifindex>`, and links it under the netdevice sysfs kobject. Unregister reverses those operations. Queue length changes call `tap_queue_resize()`.

## Dependencies

This file depends on macvlan exported helpers, tap/tun infrastructure, cdev/class APIs, netdevice notifier chains, rtnetlink, net namespace device-class namespace support, and virtio/tun offload feature definitions.

## Integration points

- Registers `MODULE_ALIAS_RTNL_LINK("macvtap")`.
- Uses `macvlan_common_setup()`, `macvlan_common_newlink()`, `macvlan_dellink()`, and `macvlan_link_register()`.
- Uses `macvlan_count_rx()` for tap RX drop accounting and updates `macvlan_dev::set_features` from tap feature negotiation.
- `macvtap_link_net()` reports the real lower device namespace through `macvlan_dev_real_dev()`.

## Risks

- Newlink must perform all failure-prone tap RX-handler setup before `macvlan_common_newlink()` because the common path cannot be fully undone afterward.
- Partial notifier failure during device-node/sysfs creation can leave state that must be cleaned during unregister.
- Tap feature negotiation can change macvlan advertised features; masks must stay compatible with lower-device capabilities.
- Queue resizing failure returns `NOTIFY_BAD`, which can affect netdevice queue-length changes.

## Test/build signals

- Runtime creation through `ip link add ... type macvtap` should create both a netdevice and a matching tap device node.
- Packet tests should cover userspace tap queues plus normal macvlan forwarding modes.
- Delete/unregister tests should verify sysfs links, class devices, minors, and tap queues are removed.
- Drop accounting tests should confirm tap callbacks update macvlan per-CPU stats.
