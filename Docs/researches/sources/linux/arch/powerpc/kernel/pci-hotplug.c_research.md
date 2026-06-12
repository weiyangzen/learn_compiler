# Research: sources/linux/arch/powerpc/kernel/pci-hotplug.c

## Purpose
This file provides PowerPC-specific PCI hotplug support for locating buses by OF node, tearing down device subtrees, rescanning partial subtrees, and releasing deferred PowerPC firmware metadata when PCI devices are removed.

## Important APIs/Data Structures
- `pci_find_bus_by_node(struct device_node *dn)`: resolves an OF node to the corresponding `struct pci_bus`.
- `pcibios_release_device(struct pci_dev *dev)`: PowerPC release hook invoked before `pci_dev` destruction.
- `pci_hp_remove_devices(struct pci_bus *bus)`: recursively removes all devices under a bus.
- `pci_hp_add_devices(struct pci_bus *bus)`: rescans and adds new devices on an existing bus.
- `find_bus_among_children()`: recursive helper for walking `bus->children`.
- `traverse_siblings_and_scan_slot()`: legacy OF-driven partial slot rescan helper.
- `struct pci_dn`: firmware-side PCI metadata obtained through `PCI_DN()` / `pci_get_pdn()`.

## Control Flow
- `pci_find_bus_by_node()` starts from `PCI_DN(dn)->phb->bus` and recursively searches child buses until it finds the bus whose OF node matches `dn`.
- `pcibios_release_device()` runs during device destruction:
  - invokes `phb->controller_ops.release_device()` when present
  - frees a `pci_dn` only if it had previously been marked `PCI_DN_FLAG_DEAD`, which means firmware metadata outlived the device itself.
- `pci_hp_remove_devices()` descends into child buses first, then iterates the bus device list in reverse order and calls `pci_stop_and_remove_bus_device()` for each device.
- `pci_hp_add_devices()` chooses a probing mode from `controller_ops.probe_mode()`:
  - `PCI_PROBE_DEVTREE`: calls `of_rescan_bus()`
  - `PCI_PROBE_NORMAL`: scans slots using OF siblings, rescans already configured bridges first, then bridges needing reconfiguration.
- After probing, it finalizes resource claiming and device registration through `pcibios_finish_adding_to_bus(bus)`.

## Dependencies
- Generic PCI hotplug/core helpers: `pci_stop_and_remove_bus_device()`, `pci_scan_slot()`, `pci_scan_bridge()`, `for_each_pci_bridge()`.
- OF layer: `pci_bus_to_OF_node()`, `of_rescan_bus()`, `of_property_read_u32()`.
- PowerPC PCI metadata: `PCI_DN()`, `pci_get_pdn()`, `pci_bus_to_host()`, `controller_ops`.
- EEH-related metadata lifetime is respected indirectly by `pcibios_release_device()`.

## Integration Points
- Works with `pci_dn.c` for deferred freeing of `pci_dn` objects.
- Calls back into common resource logic in `pci-common.c` through `pcibios_finish_adding_to_bus()`.
- Uses OF scanning logic implemented in `pci_of_scan.c` when probe mode is `PCI_PROBE_DEVTREE`.
- Relies on the host-bridge-specific `probe_mode` and optional `release_device` hooks.

## Risks
- Partial rescans depend on OF topology assumptions, especially in `traverse_siblings_and_scan_slot()`. If firmware topology does not match actual device layout, devices can be missed.
- Removal walks buses depth-first and devices in reverse order; any out-of-tree consumer expecting a different teardown order could break.
- `pcibios_release_device()` assumes only dead `pci_dn` objects should be freed there; an incorrect dead/alive flag transition would cause either leaks or use-after-free.

## Test/Build Signals
- Build signals: file exports `pci_find_bus_by_node`, `pci_hp_remove_devices`, and `pci_hp_add_devices`, indicating it is part of the arch hotplug ABI.
- Runtime signals:
  - debug logs for add/remove operations on specific domains/bus numbers
  - hotplug scenarios where a bridge subtree is partially removed then rescanned
  - teardown of devices with `PCI_DN_FLAG_DEAD` to verify deferred metadata free paths.
