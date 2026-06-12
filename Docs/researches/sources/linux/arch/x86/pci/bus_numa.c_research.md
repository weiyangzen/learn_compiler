# Research: sources/linux/arch/x86/pci/bus_numa.c

## Purpose
This file is the shared x86 PCI root-resource and NUMA bookkeeping layer. It owns the global list of discovered PCI root buses, provides node lookup by bus number, converts stored aperture data into resource lists for root-bus scanning, and offers allocation/update helpers used by native host-bridge probe code.

## Important APIs/Data Structures
- `LIST_HEAD(pci_root_infos)` is the global registry of discovered root buses.
- `struct pci_root_info` and `struct pci_root_res` are defined in `bus_numa.h` and manipulated here.
- `x86_pci_root_bus_node()` returns the NUMA node associated with a root bus.
- `x86_pci_root_bus_resources()` populates a resource list for a root bus from hardware-probed information or defaults.
- `alloc_pci_root_info()` allocates and initializes a new root-bus descriptor.
- `update_res()` inserts or merges I/O or memory apertures into a root descriptor.

## Control Flow
Callers such as AMD or Broadcom host-bridge code first create entries with `alloc_pci_root_info()` and add windows through `update_res()`. Later, when the generic x86 PCI layer wants to scan a root bus, it calls `x86_pci_root_bus_node()` to discover its NUMA node and `x86_pci_root_bus_resources()` to obtain the bridge's resource windows.

`x86_pci_root_bus_resources()` checks whether the bus has a recorded `pci_root_info`. If so, it emits a debug message, ensures a bus-number resource exists, and appends every stored `pci_root_res`. If not, it falls back to historical default resources by adding the global `ioport_resource` and `iomem_resource`.

## Dependencies
- Linux PCI and range/resource list support from the included headers.
- `bus_numa.h` for the shared data structures and declarations.
- Consumers in the local x86 PCI stack, especially host-bridge discovery code and common root scanning.

## Integration Points
- AMD and Broadcom host-bridge paths populate `pci_root_infos` through this file.
- `common.c` consumes `x86_pci_root_bus_node()` and `x86_pci_root_bus_resources()` during `pcibios_scan_root()`.
- `acpi.c` uses `x86_pci_root_bus_node()` for `_PXM` fallback and `x86_pci_root_bus_resources()` when `_CRS` data is ignored.

## Risks
- If multiple discovery paths populate overlapping root-bus entries incorrectly, `x86_find_pci_root_info()` will return only the first matching start bus and hide ambiguity.
- `update_res()` merges adjacent or overlapping resources solely by flag match, so a bad caller can accidentally collapse distinct windows.
- Falling back to full `ioport_resource` and `iomem_resource` is broad and permissive; it preserves behavior but can hide missing hardware-probe data.

## Test/Build Signals
- Build inclusion is unconditional in the x86 PCI Makefile.
- Debug prints for `hardware-probed resources` versus `using default resources` are the main runtime signal.
- Correct list population is observable indirectly through root-bus resource assignment during PCI enumeration.
