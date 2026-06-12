# Research: sources/linux/net/ieee802154/core.h

## Purpose

`core.h` defines the private cfg802154 registered-device wrapper and internal registry helpers shared by IEEE 802.15.4 core and netlink code.

## Important APIs and Data Structures

- `struct cfg802154_registered_device` wraps driver `cfg802154_ops`, registry list linkage, PHY index, open-device accounting, running interface count, WPAN interface list/generation, interface ID allocation, and the embedded `struct wpan_phy`.
- `wpan_phy_to_rdev()` converts an embedded `wpan_phy` pointer to its containing registered device.
- Extern registry state is `cfg802154_rdev_list` and `cfg802154_rdev_list_generation`.
- Internal APIs are `cfg802154_switch_netns()`, `cfg802154_dev_free()`, `cfg802154_rdev_by_wpan_phy_idx()`, and `wpan_phy_idx_to_wpan_phy()`.

## Control Flow

This header does not execute control flow; it establishes the object layout and helper conversions used by core registration and netlink lookup paths. The `wpan_phy` member is deliberately last and aligned so private driver data can be addressed consistently through `wpan_phy_priv()`.

## Dependencies

It depends on public cfg802154 definitions from `<net/cfg802154.h>`, list handling, wait queues, netdevice alignment, and the embedded device model used by `struct wpan_phy`.

## Integration Points

`core.c` allocates and manages `cfg802154_registered_device` objects. `nl802154.c`, `nl-phy.c`, and `rdev-ops.h` use this header to resolve netlink targets and invoke driver operations through the registered device.

## Risks

The structure layout comment notes that `wpan_phy` must remain last and sufficiently aligned; moving it can break private-data layout assumptions. Fields have different locking domains, including devlist mutex, RTNL, and RCU, so users must follow the access comments. `wpan_phy_to_rdev()` uses `BUG_ON(!wpan_phy)`, making null misuse fatal.

## Test and Build Signals

Build signals include successful compilation of core, netlink, and rdev wrappers against the shared structure. Runtime signals include correct PHY-to-rdev conversion, stable interface list generation counts, and lockdep-clean access to fields marked RTNL or RCU protected.
