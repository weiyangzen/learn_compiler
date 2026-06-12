# Research: sources/linux/include/linux/device/driver.h

## Purpose
`device/driver.h` declares the driver-specific portion of the driver model: `struct device_driver`, probe strategy, driver registration, driver attributes, device iteration under a driver, deferred probe helpers, and module/builtin registration macros.

## Important APIs/data structures
`enum probe_type` selects default, asynchronous-preferred, or forced-synchronous probing. `struct device_driver` contains driver name, bus, module owner, built-in module name, bind attribute suppression, probe type, OF/ACPI match tables, probe/sync_state/remove/shutdown/suspend/resume callbacks, default driver and bound-device groups, PM ops, coredump callback, private core pointer, and a Rust-only post-unbind callback slot.

APIs include `driver_register()`, `driver_unregister()`, `driver_find()`, probe-completion waits, `struct driver_attribute` and attribute macros, driver sysfs file create/remove, `driver_set_override()`, driver device iteration/find helpers, deferred probe functions, `driver_init()`, `module_driver()`, and `builtin_driver()`.

## Control flow
A bus-specific driver wrapper fills `struct device_driver` and registers it. The driver core matches devices, invokes probe according to strategy and deferral state, exposes attributes, handles unbind/remove/shutdown/PM callbacks, and unregisters on module exit or built-in lifecycle.

## Dependencies
It depends on kobject, klist, PM, bus types and match typedefs, module infrastructure, OF/ACPI match IDs, and device forward declarations.

## Integration points
It integrates individual driver implementations with buses, sysfs, module init/exit patterns, deferred probing, firmware matching, PM, and device coredump support.

## Risks
Probe type changes boot ordering and concurrency. Sysfs bind/unbind suppression affects userspace control. `driver_find_device*()` returns referenced devices that need release. Deferred probe APIs must be used carefully to avoid permanent missing dependencies.

## Test/build signals
Build signals include driver modules using `module_driver()` and built-in drivers using `builtin_driver()`. Runtime signals include registration, matching/probing, async/deferred probe behavior, driver attributes, device iteration, coredump callback invocation, and clean unregister.
