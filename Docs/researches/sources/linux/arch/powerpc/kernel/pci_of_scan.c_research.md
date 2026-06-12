# Research: sources/linux/arch/powerpc/kernel/pci_of_scan.c

## Purpose
This file implements Open Firmware/device-tree-based PCI enumeration for PowerPC. It translates OF address encodings into PCI resources, creates `pci_dev` objects from device-tree nodes, recursively builds subordinate buses from bridge nodes, and supports rescanning already existing buses.

## Important APIs/Data Structures
- `pci_parse_of_flags(u32 addr0, int bridge)`: decodes OF PCI address-space flags into Linux `IORESOURCE_*` and PCI BAR flags.
- `of_create_pci_dev(struct device_node *node, struct pci_bus *bus, int devfn)`: allocates and initializes a `pci_dev` from DT properties.
- `of_scan_pci_bridge(struct pci_dev *dev)`: creates or finds subordinate buses and parses their ranges.
- `of_scan_bus()` / `of_rescan_bus()`: public entry points for initial scan and rescan.
- Internal helpers:
  - `get_int_prop()`
  - `of_pci_parse_addrs()`
  - `of_scan_pci_dev()`
  - `__of_scan_bus()`
- Resource-related types: `struct pci_bus_region`, `struct resource`.

## Control Flow
- `of_create_pci_dev()` allocates `pci_dev`, binds the DT node, copies IDs/class/revision from DT properties, determines header type from node type, parses assigned addresses or `reg`, applies early fixups, and registers the device with `pci_device_add()`.
- `of_pci_parse_addrs()` walks `assigned-addresses` or falls back to `reg`, decodes each entry with `pci_parse_of_flags()`, and fills BAR/ROM resources after translating bus addresses through `pcibios_bus_to_resource()`.
- `of_scan_pci_dev()` skips unavailable nodes, validates `reg`, avoids recreating already present devices via `pci_get_slot()`, checks EEH removed state when enabled, and otherwise calls `of_create_pci_dev()`.
- `__of_scan_bus()` scans all direct child nodes, applies `pcibios_setup_bus_self()` unless this is a rescan of an existing bridge, then recursively scans each discovered PCI-PCI bridge with `of_scan_pci_bridge()`.
- `of_scan_pci_bridge()` reads `bus-range` and `ranges`, creates or reuses a subordinate `pci_bus`, fills its bridge resources from OF ranges, chooses probe mode from the host bridge, then either recursively continues OF scanning or falls back to generic `pci_scan_child_bus()`.

## Dependencies
- OF core: `of_get_property()`, `of_node_is_type()`, `of_device_is_available()`, child iteration.
- Generic PCI core: `pci_alloc_dev()`, `pci_device_add()`, `pci_add_new_bus()`, `pci_find_bus()`, `pci_scan_child_bus()`, `pci_dev_assign_slot()`.
- PowerPC PCI arch helpers: `pci_domain_nr()`, `pcibios_bus_to_resource()`, `pcibios_setup_bus_self()`, `pci_bus_to_host()`.
- Optional EEH integration through `pdn_to_eeh_dev()` and `EEH_DEV_REMOVED`.

## Integration Points
- Used by `pci-common.c` and `pci-hotplug.c` when a PHB or bus is in `PCI_PROBE_DEVTREE` mode.
- Consumes `pci_dn`/EEH metadata created elsewhere to avoid recreating permanently removed devices.
- Bridges DT-assigned resource descriptions into the generic PCI core data model.

## Risks
- OF parsing is strict about `bus-range`, `ranges`, and `reg` sizes; malformed firmware nodes cause buses or devices to be skipped entirely.
- Resource translation depends on OF bindings and host-bridge offsets being correct. Bad `assigned-addresses` data propagates directly into BAR resources.
- `multifunction` is hardcoded to `0`, explicitly acknowledging this may be inaccurate until later probing clarifies the device layout.

## Test/Build Signals
- Build signals: exported OF scan/rescan entry points and use of generic PCI fixup hooks.
- Runtime signals:
  - DEVTREE probe mode should enumerate devices without generic config-space scanning
  - bridge DT nodes must produce correct subordinate bus names/resources
  - hotplug rescans through `of_rescan_bus()` should add only missing devices.
