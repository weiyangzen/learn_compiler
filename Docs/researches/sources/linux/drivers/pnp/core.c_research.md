# Research: sources/linux/drivers/pnp/core.c

## Purpose
This file implements core PNP protocol and device registration. It owns global PNP protocol/device lists, creates PNP devices, registers them with the driver model, and initializes the PNP bus.

## Important APIs/data structures
- `pnp_protocols` tracks registered protocols; `pnp_global` tracks all PNP devices; `pnp_lock` protects shared lists.
- `pnp_platform_devices` signals that ACPI or PNPBIOS enumerated platform devices, reducing blind legacy probing elsewhere.
- `pnp_register_protocol()` assigns protocol numbers and registers the protocol device.
- `pnp_alloc_dev()` allocates and initializes a `struct pnp_dev` with IDs, parent protocol device, DMA mask, and release callback.
- `__pnp_add_device()` and `pnp_add_device()` apply fixups, list the device, register it, and report IDs.

## Control flow
`pnp_init()` registers `pnp_bus_type` at `subsys_initcall`. Protocol drivers register themselves, then allocate devices and call `pnp_add_device()` or card paths. Device release frees IDs, resources, options, and the device object. Registration failure paths remove list entries to avoid stale global/protocol links.

## Dependencies
The file depends on Linux device core, module parameters, mutex/list helpers, DMA mask helpers, and private helpers from `base.h` such as `pnp_fixup_device()` and resource cleanup.

## Integration points
Protocol backends for ACPI, PNPBIOS, and ISA PnP call into this file. Driver matching and sysfs groups come from `driver.c` and `interface.c` through `pnp_bus_type` and `pnp_dev_groups`. Quirks are applied before devices are exposed to the driver model.

## Risks
Protocol numbering scans the list for the lowest unused number; list corruption would affect device names. `pnp_add_device()` assumes non-card devices and rejects devices already attached to a card. Release callbacks free option/resource lists, so callers must not keep raw pointers after `put_device()`.

## Test/build signals
Runtime signals include successful `bus_register()` for `pnp`, protocol devices named `pnpN`, device names of the form `protocol:device`, and exported `pnp_platform_devices` changes after ACPI/PNPBIOS enumeration.
