# Research: sources/linux/drivers/base/firmware.c

## Purpose
`firmware.c` is a small initializer for the top-level firmware kobject. It creates `/sys/firmware` infrastructure that other firmware-related subsystems can populate.

## Important APIs/Data Structures
The only exported symbol is `struct kobject *firmware_kobj`. The sole initializer is `firmware_init()`, which creates the kobject with `kobject_create_and_add("firmware", NULL)`.

## Control Flow
`firmware_init()` runs during driver-model initialization, attempts to create the root kobject, returns `-ENOMEM` on failure, and otherwise leaves the global pointer set for later users.

## Dependencies
It depends on the generic kobject and device infrastructure plus `base.h` for driver-core integration.

## Integration Points
`driver_init()` invokes `firmware_init()` before later firmware-loader code registers class devices or sysfs fallback state. Other firmware-related kernel components can attach children beneath `firmware_kobj`.

## Risks
The file has no local teardown and assumes the root kobject is effectively global for system lifetime. A failure here removes a root anchor that other firmware components may expect to exist.

## Test/Build Signals
The main runtime signal is successful creation of `/sys/firmware`. Build-wise this file is simple, but failure would show as `-ENOMEM` propagation from `driver_init()` or missing firmware-related sysfs hierarchy.
