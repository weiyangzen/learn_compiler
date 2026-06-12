# Research: sources/linux/drivers/base/auxiliary.c

## Purpose
Implements the Linux auxiliary bus, a logical bus for child devices split out of a more complex parent driver when those children are not physical DT/ACPI/MFD devices but still need normal driver-model matching, probing, and lifetime management.

## Important APIs/data structures
- `auxiliary_bus_type`: bus descriptor with match, uevent, probe, remove, and shutdown callbacks.
- Matching helpers `auxiliary_match_id()` and `auxiliary_match()`, based on the prefix of `dev_name()` before the last dot.
- Device lifecycle APIs: `auxiliary_device_init()`, `__auxiliary_device_add()`, `auxiliary_device_create()`, `auxiliary_device_destroy()`, and `__devm_auxiliary_device_create()`.
- Driver lifecycle APIs: `__auxiliary_driver_register()` and `auxiliary_driver_unregister()`.
- Utility `dev_is_auxiliary()` and init hook `auxiliary_bus_init()`.

## Control flow
- Parent drivers initialize an `auxiliary_device`, set parent/name/id/release, and add it to the auxiliary bus. Convenience helpers can allocate, initialize, add, and later destroy the device.
- Driver registration constructs a derived driver name from `modname` and optional `auxdrv->name`, then registers with the driver core.
- When the core probes a match, `auxiliary_bus_probe()` attaches the device to its PM domain and invokes the auxiliary driver’s probe with the matched ID entry.
- Remove/shutdown dispatch optional callbacks from the bound auxiliary driver.

## Dependencies
- Device core, PM domains/runtime PM, module infrastructure, and the public `<linux/auxiliary_bus.h>` API.
- `CONFIG_AUXILIARY_BUS` controls compilation and also affects `base.h` stubs and `drivers/base/Makefile`.

## Integration points
- Designed to let parent drivers export subfunctions to other drivers or even other subsystems without pretending those subfunctions are physical devices.
- Uevent generation emits `MODALIAS=auxiliary:<name-prefix>`, allowing module autoload based on auxiliary IDs.
- Auxiliary devices can be devm-managed and can additionally expose sysfs IRQ files through `auxiliary_sysfs.c`.

## Risks
- Name formatting is central to matching; mistakes in `modname.name.id` composition break binding silently.
- Convenience `auxiliary_device_create()` allocates and owns the device object itself, which is simple but constrains custom embedding patterns unless callers use the lower-level APIs.
- PM-domain attach occurs in probe and warns on failure, so auxiliary devices inherit some power-management complexity from normal driver-core behavior.

## Test/build signals
- `WARN_ON(!auxdrv->probe)` and `WARN_ON(!auxdrv->id_table)` catch invalid driver registration.
- Successful bus registration happens during early driver-core init through `auxiliary_bus_init()`.
- Visible sysfs bus membership and auxiliary modalias uevents are strong runtime indicators.
