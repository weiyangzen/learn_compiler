# Research: sources/linux/drivers/nvmem/layouts.c

## Purpose
This file implements the NVMEM layout bus, allowing dynamic layout parsers to bind to an `nvmem-layout` device-tree child node and add cells to an already registered NVMEM provider.

## Important APIs/data structures
The private helpers convert between `struct device`, `struct nvmem_layout`, and `struct nvmem_layout_driver`. The file defines `nvmem_layout_bus_type` and exports `__nvmem_layout_driver_register()`, `nvmem_layout_driver_unregister()`, and `of_nvmem_layout_get_container()`. Internal functions create, populate, and destroy layout devices.

## Control flow
NVMEM core calls `nvmem_populate_layout()` after adding a provider. This finds the `nvmem-layout` child, skips nodes without `compatible` and fixed-layout nodes handled by core, avoids already-populated nodes, creates one layout device under the provider, sets OF node and DMA masks, adds it to the `nvmem-layout` bus, and marks the node populated. Layout driver probe then sets `layout->add_cells` and calls `nvmem_layout_register()` in the core. Destroy clears the populated flag and unregisters the layout device.

## Dependencies
The file depends on the Linux device model, OF matching and modalias uevents, DMA mask setup, MSI OF configuration, NVMEM provider/consumer headers, and private `internals.h` definitions.

## Integration points
`core.c` registers and unregisters the layout bus at NVMEM subsystem init/exit and calls populate/destroy during provider lifetime. Layout modules such as `onie-tlv.c` and `sl28vpd.c` register `nvmem_layout_driver` instances that bind through this bus.

## Risks
Only a single layout device is expected per provider; multiple or malformed layout nodes are skipped or unsupported. Correct OF populated-flag handling is required to avoid duplicate devices. Fixed-layout is intentionally skipped here and parsed manually by core, so behavior is split between files.

## Test/build signals
Build signals require `CONFIG_OF` and `CONFIG_NVMEM_LAYOUTS`. Runtime signals include registration of the `nvmem-layout` bus, modalias uevents for layout devices, layout driver probe when compatible nodes exist, and cleanup of populated flags during provider removal.
