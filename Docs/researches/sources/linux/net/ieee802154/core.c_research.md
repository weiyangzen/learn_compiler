# Research: sources/linux/net/ieee802154/core.c

## Purpose

`core.c` implements the cfg802154/wpan PHY core. It allocates, registers, unregisters, and frees `wpan_phy` devices, tracks registered PHYs and their interfaces, handles netdevice notifications, manages namespace moves, initializes sysfs and netlink control planes, and cleans up PAN association state.

## Important APIs and Data Structures

- Global registry state is `cfg802154_rdev_list` and `cfg802154_rdev_list_generation`.
- PHY lookup/iteration APIs are `wpan_phy_find()` and `wpan_phy_for_each()`.
- Registration APIs are `wpan_phy_new()`, `wpan_phy_register()`, `wpan_phy_unregister()`, and `wpan_phy_free()`.
- Internal lookup/free APIs are `cfg802154_rdev_by_wpan_phy_idx()`, `wpan_phy_idx_to_wpan_phy()`, `cfg802154_switch_netns()`, and `cfg802154_dev_free()`.
- Netdevice and pernet hooks are `cfg802154_netdev_notifier_call()` and `cfg802154_pernet_exit()`.

## Control Flow

`wpan_phy_new()` allocates a `cfg802154_registered_device`, assigns a monotonically increasing PHY index, initializes embedded `wpan_phy` device state, queues, lists, and waitqueues, and binds it to `init_net`. Registering a PHY adds the device to sysfs, then inserts it into the global RCU list under RTNL. Unregister waits for open interfaces to close, removes the PHY from the list, synchronizes RCU readers, deletes the device, and warns if interface lists remain.

The netdevice notifier records WPAN interfaces on register, tracks running interface counts and open counts on up/down, initializes association state, and frees parent/child PAN structures on unregister. Module initialization registers pernet cleanup, sysfs, netdevice notifier, old IEEE802154 netlink, and nl802154 in order with unwind labels.

## Dependencies

The file depends on cfg802154 public types, rtnetlink, netdevice notifiers, sysfs support, generic netlink initialization from `ieee802154.h` and `nl802154.h`, PAN structures, RCU list handling, waitqueues, and device model APIs.

## Integration Points

`core.h` exposes the registered-device structure and lookup helpers to netlink/rdev wrappers. `nl-phy.c` and `nl802154.c` enumerate or look up PHYs through this registry. `pan.c` uses association structures initialized and freed here. The parent Makefile links this with sysfs, trace, netlink, header, and PAN helpers.

## Risks

PHY unregister waits on `opencount`, so notifier accounting for NETDEV_UP/DOWN must stay balanced. Interface lists are protected by RTNL or RCU depending on access path. Namespace switching temporarily makes netdevices mutable and must roll back in reverse order on failure. Association cleanup takes `association_lock`; callers adding parent/child state must respect that lock.

## Test and Build Signals

Build signals include exported PHY APIs resolving for drivers and successful initcall ordering for sysfs and netlink. Runtime signals include `phy%d` devices appearing and disappearing cleanly, RCU-safe PHY/interface enumeration, no unregister while interfaces are open, correct netns fallback to `init_net` on namespace exit, and lockdep-clean notifier handling.
