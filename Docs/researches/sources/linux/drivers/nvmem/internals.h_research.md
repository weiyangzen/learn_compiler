# Research: sources/linux/drivers/nvmem/internals.h

## Purpose
This header defines the private NVMEM core device structure and internal layout-bus hooks shared between `core.c` and `layouts.c`.

## Important APIs/data structures
`struct nvmem_device` stores provider ownership, embedded device, list node, stride/word size, ID, kref, size, read-only/root-only flags, type, compatibility bin attribute, base device, cell list, DT fixup callback, keepouts, provider read/write callbacks, optional write-protect GPIO, active layout pointer, private provider data, and sysfs cell population state. The header also declares or stubs `nvmem_layout_bus_register()`, `nvmem_layout_bus_unregister()`, `nvmem_populate_layout()`, and `nvmem_destroy_layout()`.

## Control flow
There is no runtime flow in the header, but it controls compilation: when `CONFIG_OF` is enabled, layout bus functions are external; otherwise they compile to no-op stubs so the core can build without OF layout support.

## Dependencies
It depends on Linux device definitions plus public NVMEM consumer/provider headers. The layout helpers depend conditionally on OF support.

## Integration points
`core.c` allocates and populates `struct nvmem_device`. `layouts.c` attaches `struct nvmem_layout` devices via the `layout` pointer and uses provider device fields. Provider drivers do not include this private header directly in the listed set.

## Risks
This private structure is a central internal ABI between core and layout code; field changes must be coordinated. The OF stubs must preserve core behavior on non-OF builds. Exposing too much state here can encourage tight coupling inside the subsystem.

## Test/build signals
Build signals include successful NVMEM core builds with and without `CONFIG_OF`. Runtime signals are indirect: provider registration, layout population, and teardown all rely on this structure being initialized consistently.
