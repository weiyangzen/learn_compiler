# Research: sources/linux/drivers/pci/host-bridge.c

## Purpose
`host-bridge.c` contains common helpers for locating PCI host bridges and translating resource addresses between CPU/resource space and PCI bus space using host bridge windows.

## Important APIs/Data Structures
The key exported APIs are `pci_find_host_bridge()`, `pci_get_host_bridge_device()`, `pci_put_host_bridge_device()`, `pci_set_host_bridge_release()`, `pcibios_resource_to_bus()`, and `pcibios_bus_to_resource()`. The file works with `struct pci_bus`, `struct pci_host_bridge`, `struct resource_entry`, `struct pci_bus_region`, and `struct resource`.

## Control Flow
`find_pci_root_bus()` walks parent pointers to the root bus. `pci_find_host_bridge()` converts the root bus bridge device into `struct pci_host_bridge`. Device get/put helpers manage the root bridge kobject reference. `pci_set_host_bridge_release()` stores an architecture or platform release callback and callback data.

Resource translation iterates the host bridge `windows` list. `pcibios_resource_to_bus()` finds the window containing a resource and subtracts that window's offset. `pcibios_bus_to_resource()` builds bus-space views of windows of matching resource type, finds a containing bus region, and adds the matching offset back to produce CPU/resource addresses.

## Dependencies
The file depends on the PCI core data model, resource list helpers, host bridge window setup performed elsewhere in PCI enumeration, and module exports.

## Integration Points
ACPI hotplug helpers use `pci_find_host_bridge()` when negotiating control from firmware. PCI resource assignment and architecture code use the bus/resource translation helpers. Host bridge creator code may install release callbacks through `pci_set_host_bridge_release()`.

## Risks
If host bridge windows are absent or do not contain the supplied resource/region, translation silently uses offset zero. Resource type mismatches are skipped only in bus-to-resource translation. Callers must pair `pci_get_host_bridge_device()` with `pci_put_host_bridge_device()` to avoid reference leaks.

## Test/Build Signals
Build signals include PCI core symbol resolution and exported helper availability. Runtime signals include correct resource addresses after PCI enumeration, proper hotplug firmware-control checks that can locate the host bridge, and no reference imbalance around host bridge device get/put users.
