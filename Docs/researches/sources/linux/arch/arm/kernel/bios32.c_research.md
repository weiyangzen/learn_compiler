# Research: sources/linux/arch/arm/kernel/bios32.c

## Purpose
Provides ARM-specific PCI host initialization, device fixups, bus feature negotiation, IRQ swizzling/mapping, and early I/O window setup for non-DT PCI platforms.

## Important APIs/Data Structures
Key entry points are `pcibios_report_status()`, `pcibios_fixup_bus()`, `pci_common_init_dev()`, `pcibios_setup()`, `pcibios_align_resource()`, and `pci_map_io_early()`. It also registers several `DECLARE_PCI_FIXUP_HEADER()` callbacks for specific chipsets. Main structures are `pci_bus`, `pci_dev`, `pci_sys_data`, `pci_host_bridge`, and `resource`.

## Control Flow
Initialization begins with `pci_common_init_dev()`: optional platform `preinit`, host-controller setup via `pcibios_init_hw()`, optional `postinit`, then resource claim/assignment and device enumeration. Per-bus setup in `pcibios_fixup_bus()` first derives supported features from device status, then programs command/cache-line settings and bridge flags. Separate helpers swizzle interrupt pins, call platform IRQ mappers, and create I/O resources when a controller did not provide one.

## Dependencies
Depends on generic PCI core APIs, ARM machine PCI callbacks in `struct hw_pci`, I/O port resources, cache line size constants, and legacy platform chipset knowledge.

## Integration Points
Connects board-specific PCI host drivers to generic PCI enumeration. Exports bus fixup helpers, maps the fixed PCI I/O virtual window, and influences IRQ routing and resource placement seen by all PCI devices.

## Risks
Most fixups are chipset-specific and imperative; wrong register programming can hang buses or hide resources. Resource alignment and swizzle logic also affect downstream device accessibility.

## Test/Build Signals
Boot logs report bus features and optional debug traces. Working PCI discovery, stable IRQ routing, and correct resource claims are the practical runtime signals.
