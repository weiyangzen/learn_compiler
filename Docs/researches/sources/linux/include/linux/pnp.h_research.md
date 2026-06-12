# Research: sources/linux/include/linux/pnp.h

## Purpose
Defines Linux Plug and Play device, card, driver, protocol, resource, and registration interfaces.

## Important APIs/data structures
Key structures are `struct pnp_card`, `struct pnp_card_link`, `struct pnp_dev`, `struct pnp_driver`, `struct pnp_card_driver`, `struct pnp_protocol`, `struct pnp_id`, and `struct pnp_fixup`. Inline helpers expose IO, memory, IRQ, and DMA resources. APIs include device attach/detach, card device request/release, driver registration, auto configuration, start/stop/activate/disable, ID comparison, and `module_pnp_driver()`.

## Control flow
Protocols discover devices/cards, PnP drivers match IDs, resource helpers read or configure allocations, and drivers activate or disable devices through protocol callbacks. Card drivers can request grouped devices from one card link.

## Dependencies
The header depends on device core, lists, errno, module device tables, console suspend state, resources, and optional ACPI/ISA/PNPBIOS protocols.

## Integration points
It integrates legacy ISA PnP, PNPBIOS, PNPACPI, driver core registration, resource management, proc entries, and console suspend policy.

## Risks
Disabled `CONFIG_PNP` stubs generally return `-ENODEV`, `NULL`, or zero depending on operation. IRQ/DMA missing values return `(resource_size_t)-1`, which callers must not treat as a valid resource.

## Test/build signals
Build with `CONFIG_PNP`, `CONFIG_ISAPNP`, `CONFIG_PNPBIOS`, and `CONFIG_PNPACPI` combinations. Probe tests should cover resource validity, inactive configuration, console devices, and driver/card unregister.
