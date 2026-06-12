# Research: sources/linux/net/ieee802154/sysfs.h

## Purpose
This header declares the IEEE 802.15.4 WPAN PHY sysfs interface used by cfg802154 core code. It is the small public boundary for registering/unregistering the sysfs class and for referencing the class object.

## Important APIs and Data Structures
- `wpan_phy_sysfs_init()` registers the WPAN PHY sysfs class.
- `wpan_phy_sysfs_exit()` unregisters the class.
- `extern const struct class wpan_phy_class` exposes the class definition to other IEEE 802.15.4 core files.

## Control Flow
The header has no runtime control flow. It supplies declarations so core initialization can call the sysfs init function, cleanup can call the exit function, and device registration can bind PHY devices to `wpan_phy_class`.

## Dependencies
The declarations depend on `struct class` from the Linux device model, but the header itself does not include `<linux/device.h>`. Including C files must provide the needed type visibility through their own includes or through prior headers.

## Integration Points
The header integrates `sysfs.c` with the rest of the IEEE 802.15.4 subsystem. Any code that creates `wpan_phy` devices needs the exported class; subsystem initialization and teardown need the lifecycle calls.

## Risks
Because the header is minimal, the main risk is include-order fragility if a user references `struct class` without including a header that declares it. The include guard prevents duplicate declaration conflicts.

## Test and Build Signals
Build signals are limited to successful inclusion by IEEE 802.15.4 core code and clean linkage against the definitions in `sysfs.c`. Runtime validation belongs to the `sysfs.c` lifecycle and device-registration paths.
