# Research: sources/linux/drivers/extcon/extcon.h

## Purpose
This private extcon header defines the internal `struct extcon_dev` used by the external connector core. It is included by `extcon.c` and complements the public provider API in `linux/extcon-provider.h` with framework-owned state, sysfs wiring, notifier heads, and registration bookkeeping.

## Important APIs/Data Structures
`struct extcon_dev` is the only definition in this file. Provider drivers fill only `name`, `supported_cable`, and `mutually_exclusive`; the core fills `dev`, `id`, `state`, `nh_all`, per-cable `nh`, `entry`, `lock`, `max_supported`, `extcon_dev_type`, `cables`, and mutually exclusive sysfs attribute storage. The `supported_cable` list must end with `EXTCON_NONE`, while `mutually_exclusive` is an optional zero-terminated array of bitmasks over cable indices.

## Control Flow
The header has no executable control flow. Its comments define the lifecycle contract: allocation or static setup provides user-initializing data, `extcon_dev_register()` overwrites internal fields, and unregister/free paths reclaim framework allocations.

## Dependencies
It depends on `<linux/extcon-provider.h>` for connector IDs, property value types, and provider-facing declarations. It also relies on Linux device model, raw notifier, list, spinlock, and sysfs attribute types through transitive kernel headers.

## Integration Points
`extcon.c` uses the structure for all state transitions, sysfs groups, notifier registration, device registration, OF lookup, and class-device discovery. Extcon provider drivers should treat this as an internal layout and use provider APIs rather than touching framework-owned fields.

## Risks
Because the header exposes the full internal structure, out-of-tree drivers could accidentally depend on internal fields. The `state` bitmask is `u32`, so the documented and implemented maximum is 32 supported cables. Mis-specified `mutually_exclusive` masks can reject valid states or allow invalid combinations.

## Test/Build Signals
This header builds with the extcon core. Useful signals are successful compilation of `drivers/extcon/extcon.o`, provider driver builds that include `linux/extcon-provider.h`, and runtime/sysfs checks that registered extcon devices expose the expected cable and `mutually_exclusive` groups.
