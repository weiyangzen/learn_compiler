# Research: sources/linux/net/ieee802154/sysfs.c

## Purpose
This file provides the sysfs class for IEEE 802.15.4 WPAN PHY devices. It exposes simple PHY identity attributes and wires suspend/resume device power-management callbacks to cfg802154 registered-device operations.

## Important APIs and Data Structures
- `wpan_phy_class` is the exported `struct class` named `ieee802154`.
- `wpan_phy_sysfs_init()` registers the class; `wpan_phy_sysfs_exit()` unregisters it.
- `dev_to_rdev()` converts a class device back to `struct cfg802154_registered_device`.
- `index_show()` and `name_show()` expose the PHY index and device name through read-only sysfs attributes.
- `wpan_phy_release()` releases the registered device via `cfg802154_dev_free()`.
- Optional `wpan_phy_suspend()` and `wpan_phy_resume()` call driver ops through `rdev_suspend()` and `rdev_resume()`.

## Control Flow
On init, `class_register(&wpan_phy_class)` creates the class and attaches its default attribute groups. Each PHY device in the class exposes `index` and `name`. If `CONFIG_PM_SLEEP` is enabled and a driver provides suspend/resume callbacks, suspend and resume take `rtnl_lock()`, dispatch the cfg802154 operation through the rdev wrapper, and release RTNL afterward. Device release returns ownership to cfg802154 cleanup.

## Dependencies
The file depends on Linux device-class sysfs APIs, RTNL locking, cfg802154 core types, `core.h` for registered-device internals, and `rdev-ops.h` wrappers for suspend/resume. It is paired with `sysfs.h`, which exports the class and lifecycle functions.

## Integration Points
The class name `ieee802154` controls where WPAN PHY devices appear in sysfs. The exported `wpan_phy_class` is used by cfg802154 device registration code outside this file. Power-management integration depends on `rdev->ops` callbacks supplied by IEEE 802.15.4 PHY drivers.

## Risks
The `dev_to_rdev()` container conversion assumes every device passed through the class belongs to `struct cfg802154_registered_device`. Suspend/resume callbacks run under RTNL, so callback implementations must avoid lock-order inversions. Attribute formatting uses `sprintf()`, which is common for simple sysfs values here but relies on fixed, bounded data.

## Test and Build Signals
Compile signals include successful class registration and the presence of `CONFIG_PM_SLEEP` variants. Runtime checks include verifying `/sys/class/ieee802154/.../index` and `/sys/class/ieee802154/.../name`, device release cleanup, and suspend/resume paths with a driver implementing cfg802154 PM ops.
