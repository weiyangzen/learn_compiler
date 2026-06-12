# Research: sources/linux/drivers/acpi/acpica/hwpci.c

## Purpose
Derives the effective PCI segment/bus/device/function tuple for a PCI configuration operation region by walking from the region’s namespace location up to a PCI root bridge and interrogating actual PCI configuration space for bridge topology.

## Important APIs/Data Structures
- Public entry point: `acpi_hw_derive_pci_id`.
- Local helpers: `acpi_hw_build_pci_list`, `acpi_hw_process_pci_list`, `acpi_hw_delete_pci_list`, `acpi_hw_get_pci_device_info`.
- `struct acpi_pci_id` is updated in place.
- Local linked-list nodes use `struct acpi_pci_device { acpi_handle device; struct acpi_pci_device *next; }`.

## Control Flow
`acpi_hw_derive_pci_id` validates input, builds a device list from the target PCI region upward to the root bridge, walks the list to refine bus/device/function numbers, and then frees the temporary list. `acpi_hw_build_pci_list` repeatedly asks for each parent namespace handle until it reaches the specified root bridge, pushing parent devices onto a linked list. `acpi_hw_process_pci_list` then walks downward through that list, maintaining a current bus number and “previous device was bridge” flag. `acpi_hw_get_pci_device_info` ignores non-device objects and devices without `_ADR`, extracts device/function from `_ADR`, conditionally updates the bus number if the previous device was a bridge, reads PCI header type to detect bridges, and if the current device is a bridge reads primary and secondary bus numbers from config space to update the running state.

## Dependencies
Includes `accommon.h` and depends on namespace traversal (`acpi_get_parent`, `acpi_get_type`), AML evaluation of `_ADR`, and OS PCI configuration reads.

## Integration Points
Used during initialization of PCI configuration operation regions so field accesses hit the correct bus topology after firmware and OS have assigned bus numbers. It bridges namespace topology with actual live PCI config space.

## Risks
The algorithm is intentionally non-recursive and depends on the namespace path between region and root bridge being faithful to PCI topology. Missing `_ADR` values cause devices to be ignored, which may be correct or may hide firmware description issues. Bridge handling is also stateful: the bus number used for a downstream device depends on whether the previously visited device was identified as a bridge.

## Test/Build Signals
The strongest signals are the `ACPI_DB_OPREGION` debug traces showing input/output PCI IDs. Useful coverage includes single-device paths, multiple nested bridges, non-device namespace nodes in the path, missing `_ADR`, and failed PCI config reads on bridge registers.
