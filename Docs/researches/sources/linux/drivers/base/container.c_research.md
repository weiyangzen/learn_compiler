# Research: sources/linux/drivers/base/container.c

## Purpose
`container.c` defines the minimal driver-core bus used for container devices. It registers the `"container"` subsystem as a system bus and supplies basic online/offline callbacks so container devices can participate in the standard device hotplug model.

## Important APIs and Data Structures
- `container_subsys`: the sole `struct bus_type` defined here, with `.name` and `.dev_name` both set to `"container"`.
- `trivial_online()`: always returns success and acts as the bus-level online callback.
- `container_offline()`: converts a generic `struct device` into `struct container_dev` and invokes the device-specific `offline` callback if present.
- `container_dev_init()`: boot-time registration entry point calling `subsys_system_register(&container_subsys, NULL)`.

## Control Flow
- System initialization runs `container_dev_init()`, which asks the generic bus layer to register `container_subsys` as a system subsystem under `/sys/devices/system`.
- During device hotplug operations, the driver core invokes `container_subsys.online` or `.offline`. Online always succeeds through `trivial_online()`.
- Offline dispatch is conditional: `container_offline()` checks for a container-specific callback and forwards to it when available, otherwise it treats offline as a no-op success.

## Dependencies
- The file is intentionally thin and relies almost entirely on the generic bus/subsystem logic in `"base.h"` and `bus.c`.
- Type conversion uses `to_container_dev()` from `<linux/container.h>`.
- Registration depends on `subsys_system_register()` to create the backing bus, root device, and sysfs placement.

## Integration Points
- Container devices registered elsewhere in the kernel attach to `container_subsys` and inherit the generic system-bus sysfs structure created by `bus.c`.
- The offline callback path lets container-specific code participate in standard online/offline transitions without each user having to define a separate bus type.

## Risks
- Because online is unconditional, any admission control or state validation must happen in the individual container device callbacks, not in this bus layer.
- Offline behavior is only as correct as the optional `container_dev.offline` implementation supplied by users; the framework itself provides no additional synchronization or cleanup.
- Registration failure only logs an error, so missing container bus initialization would manifest later as absent sysfs nodes or failed device registration elsewhere.

## Test and Build Signals
- Build-time scope is minimal; this file should compile as long as the container core types and the generic bus layer are present.
- Runtime success is visible via successful `subsys_system_register()` and creation of the system-bus hierarchy for container devices.
- Validation is mostly integration-level: registering a container device should place it on the container bus, and device offline should call the custom offline hook when one is provided.
- There are no file-local tests or debug hooks here.
