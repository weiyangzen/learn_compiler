# Research: sources/linux/drivers/pci/setup-bus.c

## Purpose
This file performs PCI bus resource sizing, assignment, bridge-window programming, resource claiming, and retry/reallocation policy. It is the main PCI core allocator for I/O, MMIO, prefetchable MMIO, hotplug reserve windows, SR-IOV optional resources, and bridge subtree reassignment.

## Important APIs and Data Structures
- `struct pci_dev_resource` snapshots a resource, owning device, requested extra size, minimum alignment, and flags while allocation is retried.
- `pci_dev_res_add_to_list()` records optional or failed resources for later reassignment or restore.
- `pbus_select_window()` chooses the correct parent/root/bridge window for a resource type.
- `pci_resource_is_optional()` marks SR-IOV BARs, disabled ROM BARs, and zero-sized bridge windows as optional.
- Exported entry points include `pci_bus_size_bridges()`, `pci_bus_assign_resources()`, `pci_bus_claim_resources()`, `pci_assign_unassigned_bridge_resources()`, and `pci_assign_unassigned_bus_resources()`.
- `pci_assign_unassigned_root_bus_resources()` is the top-level retry allocator for a root bus.
- `pci_do_resource_release_and_resize()` supports BAR resize by releasing affected BARs/windows, applying ReBAR size, and restoring on failure.

## Control Flow
Sizing is bottom-up. `__pci_bus_size_bridges()` recurses into child buses, handles CardBus separately, checks bridge capabilities, and sizes I/O, prefetchable MMIO, and non-prefetchable MMIO windows. `pbus_size_io()` and `pbus_size_mem()` compute required and optional sizes, preserve alignment, mark unused windows disabled, and add optional growth requests to a realloc list.

Assignment is top-down/depth-first. Devices are sorted by alignment, required resources are assigned before optional ones, failures are collected, and retry rounds may release bridge windows so a larger subtree allocation can be attempted. Bridge programming writes I/O, MMIO, and prefetchable base/limit registers, temporarily disabling ambiguous windows while updating multi-register apertures.

Root-bus assignment decides whether PCI reallocation is enabled by user option or SR-IOV auto-detection, then repeats size/assign passes up to bus-depth limits. Hotplug bridge extra space is distributed down the hierarchy before assignment.

## Dependencies
The allocator depends on resource tree APIs (`request_resource_conflict()`, `release_resource()`, `release_child_resources()`), PCI resource helpers from local `pci.h`, architecture hooks (`pcibios_setup_bridge()`, `pcibios_window_alignment()`), CardBus setup, ACPI IOAPIC setup, SR-IOV helpers, and ReBAR helpers. It also uses global configuration such as `pci_hotplug_io_size`, `pci_hotplug_mmio_size`, and `pci_realloc_enable`.

## Integration Points
This file integrates early PCI enumeration, hotplug, bridge setup, SR-IOV enablement, and ReBAR resizing. It calls into `setup-res.c` for individual resource assignment/claim/release and into `setup-cardbus.c` for CardBus bridge sizing/programming. Architecture code can override weak hooks for bridge setup and alignment.

## Risks
Resource retry logic mutates `struct resource` start/end/flags and must restore snapshots exactly on failure. Optional resources are intentionally allowed to fail, but required resources must not be silently reset. Bridge windows with live child resources cannot be released. Incorrect prefetchable/64-bit window selection can make previously sized resources fail to fit. The ReBAR resize path relies on bus locking, bridge-window release safety, and rollback ordering.

## Test/Build Signals
Build coverage needs `CONFIG_PCI`; additional branches depend on `CONFIG_PCI_IOV` and `CONFIG_PCI_REALLOC_ENABLE_AUTO`. Runtime signals include boot logs for bridge windows, assigned/unassigned BARs, hotplug reserve distribution, `pci=realloc` behavior, SR-IOV BAR assignment, and successful BAR resize rollback on allocation failure.
