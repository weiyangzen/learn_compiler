# Research: sources/linux/drivers/powercap/powercap_sys.c

## Purpose
This file implements the generic Linux powercap sysfs class. It lets drivers register powercap control types and nested power zones, then exposes common attributes such as `enabled`, `name`, `energy_uj`, `power_uw`, and constraint files through class devices.

## Important APIs/Data Structures
Exported APIs are `powercap_register_control_type()`, `powercap_unregister_control_type()`, `powercap_register_zone()`, and `powercap_unregister_zone()`. Important data structures include `struct powercap_control_type`, `struct powercap_zone`, `struct powercap_zone_constraint`, and the global `constraint_attrs[]` table of generated sysfs attributes.

## Control Flow
`powercap_init()` seeds all constraint attribute names and registers the `powercap` class. Control type registration initializes an IDR, lock, class device, and global list membership. Zone registration validates callbacks, attaches the zone to a control type or parent zone IDR, allocates names/constraints/attribute arrays, creates common and constraint attributes, then registers the device. Unregister paths decrement zone counts and rely on device release to free owned memory and call driver release hooks.

## Dependencies
The file depends on the driver core, sysfs device attributes, IDR allocation, mutexes, string parsing helpers, and `linux/powercap.h` contracts. It is intentionally independent of any particular hardware implementation.

## Integration Points
Hardware drivers integrate by providing `powercap_zone_ops` and optional `powercap_zone_constraint_ops`. RAPL uses this file to publish package/domain zones and power limits. Userspace integrates through `/sys/class/powercap`.

## Risks
Drivers must not unregister a control type while `nr_zones` is nonzero. Attribute arrays are sized from a maximum number of possible constraint attributes; mismatches with `POWERCAP_CONSTRAINTS_ATTRS` would be dangerous. Store paths return `-ENODATA`/`-ENOSYS` based on missing callbacks, so userspace must tolerate absent functionality.

## Test/Build Signals
Build is indicated by the `fs_initcall(powercap_init)` path and exported GPL symbols. Runtime success is a populated `/sys/class/powercap`, stable device release behavior under zone removal, and correct read/write behavior for driver-provided attributes.
