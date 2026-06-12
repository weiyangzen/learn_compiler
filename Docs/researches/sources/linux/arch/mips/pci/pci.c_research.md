# Research: sources/linux/arch/mips/pci/pci.c

## Purpose
This file is the central generic MIPS PCI implementation for many platforms. It tracks registered PCI host controllers, loads device-tree resource ranges, scans root buses, aligns and assigns resources, and provides architecture BIOS hooks such as enablement and address-to-PIO translation.

## Important APIs/data structures
- `LIST_HEAD(controllers)`: global registry of `struct pci_controller`.
- `register_pci_controller()`: platform entry point to register a host controller.
- `pcibios_scanbus()`: scans one controller’s root bus and finalizes resources/devices.
- `pci_load_of_ranges()` and `pcibios_get_phb_of_node()`: OF integration helpers.
- `pcibios_align_resource()`, `pci_address_to_pio()`, and `pcibios_enable_device()`: generic BIOS hooks.

## Control flow
Platforms populate a `pci_controller` and call `register_pci_controller()`. That function reserves the memory and I/O resources, links the controller onto `controllers`, warns if `io_map_base` is unset, and if PCI has already been initialized scans the bus under a mutex. At `subsys_initcall` time `pcibios_init()` scans all previously registered controllers. `pcibios_scanbus()` allocates a `pci_host_bridge`, seeds it with translated memory/I/O windows and controller callbacks, optionally asks the controller for its starting bus number in `PCI_PROBE_ONLY` mode, scans the root bus, tracks whether PCI domain info is needed, then either claims firmware resources or sizes/assigns bridge resources and configures PCIe settings before adding devices.

## Dependencies
- Linux PCI host-bridge and resource APIs.
- Global architecture resource trees `iomem_resource` and `ioport_resource`.
- Optional OF PCI range parsing.
- Platform-provided `pcibios_map_irq`, `pci_ops`, and optional `get_busno`.

## Integration points
- This file is the generic registration and scan path used by most platform-specific MIPS PCI host files in `arch/mips/pci/`.
- OF-based platform drivers call `pci_load_of_ranges()` here to translate DT `ranges` into `pci_controller` resources.
- Resource alignment honors `PCIBIOS_MIN_IO`, `PCIBIOS_MIN_MEM`, and controller offsets.

## Risks
- Controllers are globally accumulated and scanned later, so incorrect registration ordering or duplicated resources can cause subtle conflicts.
- Resource conflicts only print a warning and skip scanning, which can mask initialization failures.
- Static bus numbering state inside `pcibios_scanbus()` means host bridges are not fully independent.
- Platforms with unset `io_map_base` can still register and be scanned, risking broken I/O accesses later.

## Test/build signals
- Presence of warning messages such as `resource conflict` or `io_map_base unset` indicates integration issues.
- Successful bus enumeration should produce devices beneath each registered controller and, for OF users, a valid host-bridge `of_node`.
- Behavior differences under `PCI_PROBE_ONLY` versus kernel-assigned resources are an important runtime signal for platforms relying on firmware setup.
