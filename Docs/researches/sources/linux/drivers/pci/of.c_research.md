# Research: sources/linux/drivers/pci/of.c

## Purpose

This file maps PCI devices and buses to Open Firmware/device-tree nodes, parses host bridge resources from DT, handles OF interrupt mapping, supports dynamic PCI OF node creation/removal, and reads PCI-related DT policy properties.

## Important APIs/Data Structures

- `pci_set_of_node()`, `pci_release_of_node()`, `pci_set_bus_of_node()`, and `pci_release_bus_of_node()` attach and release OF nodes for devices and buses.
- `pci_host_bridge_of_msi_domain()` and `pci_host_of_has_msi_map()` discover OF MSI domains.
- `of_pci_find_child_device()` and `of_pci_get_devfn()` match child nodes by PCI devfn.
- `devm_of_pci_bridge_init()` parses host bridge resources and installs IRQ swizzle/map callbacks.
- Dynamic-node helpers include `of_pci_make_dev_node()`, `of_pci_remove_node()`, `of_pci_make_host_bridge_node()`, and `of_pci_remove_host_bridge_node()`.
- Property readers include `of_pci_get_max_link_speed()`, `of_pci_get_slot_power_limit()`, and `of_pci_get_equalization_presets()`.

## Control Flow

Device-node attachment searches the parent bus node for a matching child `reg` devfn, marks reused platform nodes, and attaches the fwnode to the PCI device. Host bridge parsing reads `bus-range`, `ranges`, and `dma-ranges`, requests resources, remaps I/O ranges, and records bridge windows. Interrupt parsing first tries a device node, then walks up PCI bridges with standard swizzling until it finds an OF node and calls `of_irq_parse_raw()`.

When dynamic OF nodes are enabled, node creation allocates a changeset, creates a child node under the parent, delegates property generation to `of_property.c`, applies the changeset, and attaches the node to the device. Removal reverts and destroys the stored changeset.

## Dependencies

The file depends on OF core, OF address/range parsing, OF IRQ mapping, irqdomain lookup, PCI resource management, platform bus device lookup, and helper property builders from `of_property.c`.

## Integration Points

PCI enumeration and host bridge setup call this file to bind firmware nodes and initialize `struct pci_host_bridge` windows. MSI setup uses OF MSI-domain discovery. Device power, PCIe link, slot power, and equalization setup code consume the DT property accessors.

## Risks

Static and dynamic OF nodes must be reference-counted correctly or nodes can leak or be freed while devices still reference them. Host bridge range parsing accepts absent `ranges` as no extra windows, but bad I/O base handling can leave I/O space unmapped. Interrupt fallback relies on Linux bus numbers, which may differ from firmware numbering if interrupt-map masks include bus bits.

## Test/Build Signals

- Build signal: relevant under `CONFIG_OF`, `CONFIG_OF_IRQ`, and `CONFIG_PCI_DYNAMIC_OF_NODES`.
- Probe signal: PCI devices get expected `dev.of_node` links or dynamic nodes.
- Resource signal: host bridge windows match DT `ranges` and `dma-ranges`.
- IRQ signal: `of_irq_parse_and_map_pci()` returns nonzero Linux IRQs for INTx-capable devices with valid OF routing.
