# Research: sources/linux/drivers/base/isa.c

## Purpose
`isa.c` implements the legacy ISA bus glue for the driver core. It maps an `isa_driver` onto one or more synthetic child devices, then delegates match/probe/remove/PM operations through the ISA-specific callbacks.

## Important APIs/Data Structures
`struct isa_dev` embeds a `struct device`, a linked-list pointer, and an ISA slot/index id. The static `isa_bus_type` provides `.match`, `.probe`, `.remove`, `.shutdown`, `.suspend`, and `.resume`. Exported entry points are `isa_register_driver()` and `isa_unregister_driver()`.

## Control Flow
`isa_bus_init()` registers the `isa` bus and its root device. `isa_register_driver()` attaches the bus to the caller's `isa_driver`, registers the driver, then allocates and registers `ndev` child devices named `<driver>.<id>`, each carrying the `isa_driver` pointer in `platform_data` and a 24-bit DMA mask. Matching succeeds only when the device's `platform_data` still points at that driver and the optional driver-specific `match` accepts the id. Unregister walks the driver's device list, unregisters each device, then unregisters the driver itself.

## Dependencies
The file depends on the generic driver core, legacy ISA abstractions from `<linux/isa.h>`, DMA-mapping support, and basic PM callbacks.

## Integration Points
ISA drivers use `isa_register_driver()` rather than registering devices and drivers separately. Once registered, ordinary driver-core probing from `dd.c` takes over and calls back into the ISA-specific probe/remove/suspend/resume hooks defined here.

## Risks
The use of `platform_data` as both ownership marker and callback context is simple but fragile if another layer overwrites it. Device creation failure after partial registration triggers full unregister, so cleanup ordering must remain correct. The file also assumes a synthetic root `isa_bus` device exists before child registration.

## Test/Build Signals
Initialization happens at `postcore_initcall`. Runtime signals include visible `isa` bus devices, expected `<driver>.<id>` naming, proper invocation of ISA callbacks, and successful teardown through `isa_unregister_driver()`. Registration with `ndev == 0` effectively becomes `-ENODEV`.
