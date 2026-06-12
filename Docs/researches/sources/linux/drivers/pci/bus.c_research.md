# Research: sources/linux/drivers/pci/bus.c

## Purpose
`bus.c` manages PCI bus resources and device-add traversal. It provides helpers to add, remove, request, allocate, clip, and iterate bus resources; starts devices on a bus; walks PCI hierarchies; and manages `struct pci_bus` references.

## Important APIs and Data Structures
- `struct pci_bus_resource` wraps additional bus resources beyond the fixed bridge-window array.
- Resource-list helpers include `pci_add_resource_offset()`, `pci_add_resource()`, and `pci_free_resource_list()`.
- Bus-resource helpers include `pci_bus_add_resource()`, `pci_bus_resource_n()`, `pci_bus_remove_resource()`, `pci_bus_remove_resources()`, `devm_request_pci_bus_resources()`, `pci_bus_alloc_resource()`, and `pci_bus_clip_resource()`.
- Device-add and traversal APIs include `pci_bus_add_device()`, `pci_bus_add_devices()`, `pci_walk_bus()`, `pci_walk_bus_reverse()`, and `pci_walk_bus_locked()`.
- Reference helpers are `pci_bus_get()` and `pci_bus_put()`.

## Control Flow
Host bridge setup can build resource windows with `pci_add_resource*()` and request them through `devm_request_pci_bus_resources()`. Allocation uses `pci_bus_alloc_resource()`, which chooses high 64-bit, full 64-bit, or 32-bit bus address regions depending on resource flags and architecture, then scans parent resources for a compatible type/prefetch window and calls `allocate_resource()`. `pci_bus_clip_resource()` trims bridge windows to fit upstream windows. Device addition runs architecture hooks, final fixups, optional OF node creation for bridges, sysfs/proc attachment, D3 update, config-state save, runtime PM enablement, binding allowance, initial driver probe, and added-state marking. Recursive add and walk helpers traverse subordinate buses under `pci_bus_sem`.

## Dependencies
The file depends on PCI resource conversion helpers, Linux resource management, OF node helpers, proc/sysfs attach functions, runtime PM, PCI fixup infrastructure, `pci_bus_sem`, and architecture weak hooks `pcibios_resource_survey_bus()` and `pcibios_bus_add_device()`.

## Integration Points
Host bridge and controller drivers feed resource windows into these helpers. PCI enumeration and hotplug paths call `pci_bus_add_devices()` after resource assignment. Device drivers observe the result through sysfs/proc entries and normal driver-core probing. `setup-res.c`, `setup-bus.c`, and controller code depend on allocation and clipping semantics.

## Risks
Resource allocation must translate correctly between CPU and bus address spaces; bad clipping or offset handling can assign unusable BARs. Prefetch/non-prefetch matching is conservative and must not allocate non-prefetch resources from prefetch-only windows. Device-add ordering is significant: resources must exist before sysfs/proc and driver binding, and runtime PM is enabled only after state save. Recursive walks require `pci_bus_sem` discipline.

## Test and Build Signals
Tests should cover host bridge window registration, resource request failure unwind, 32-bit and 64-bit BAR allocation, clipping bridge windows, recursive add order, unavailable OF nodes not binding, and forward/reverse bus walking. Build signals include OF and non-OF configs, procfs/sysfs enabled or disabled elsewhere, and 64-bit DMA address support.
