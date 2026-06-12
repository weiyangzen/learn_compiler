# Research: sources/linux/drivers/xen/xen-pciback/conf_space.h

## Purpose
This header defines the data model and function contract for pciback's virtual PCI configuration-space overlay.

## Important APIs and Data Structures
`struct config_field` describes an intercepted config register field with size, mask, init/reset/release/clean callbacks, and type-specific read/write callbacks. `struct config_field_entry` binds a field to a base offset and per-field data. The header defines interrupt type flags, `OFFSET()`, field-add helper inlines, raw config read/write wrappers, capability/header registration functions, and `xen_pcibk_get_interrupt_type()`.

## Control Flow
The inline helpers iterate sentinel-terminated `struct config_field` arrays and call `xen_pcibk_config_add_field_offset()`. No independent runtime flow exists beyond these helper loops.

## Dependencies
It depends on Linux list and errno helpers, PCI types supplied by including translation units, and pciback implementation files that define the declared functions and global `xen_pcibk_permissive`.

## Integration Points
`conf_space.c`, `conf_space_header.c`, `conf_space_capability.c`, and `conf_space_quirks.c` share this header to register and operate on the same virtual config field list. Other pciback files use the exported read/write entry points to service frontend config accesses.

## Risks
Field arrays must terminate with `.size == 0`; otherwise the inline loops overrun. Callback type must match field size. `OFFSET()` combines base and field offsets, so incorrect base offsets corrupt capability-relative handling. The `mask` field is available but not universally used by handlers.

## Test and Build Signals
Build signals are type-compatible callbacks and successful linking of all declared pciback config functions. Runtime validation is through config-space read/write behavior in the implementation files.
