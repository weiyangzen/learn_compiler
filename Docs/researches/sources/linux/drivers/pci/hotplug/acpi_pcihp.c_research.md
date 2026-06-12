# Research: sources/linux/drivers/pci/hotplug/acpi_pcihp.c

## Purpose
`acpi_pcihp.c` provides common ACPI helpers for PCI hotplug drivers. It negotiates SHPC hotplug control with firmware and detects whether ACPI namespace objects represent ejectable PCI slots.

## Important APIs/Data Structures
Exported APIs are `acpi_get_hp_hw_control_from_firmware()`, `acpi_pci_check_ejectable()`, and `acpi_pci_detect_ejectable()`. Internal helpers include `acpi_run_oshp()`, `pcihp_is_ejectable()`, and `check_hotplug()`. The file uses ACPI handles, `struct pci_dev`, `struct pci_bus`, `struct pci_host_bridge`, and `struct acpi_pci_root`.

## Control Flow
For firmware control, the helper locates the ACPI PCI root for the host bridge. If `_OSC` was used, it permits SHPC only when the host bridge is marked for native SHPC hotplug; otherwise it returns `-ENODEV`. Without `_OSC`, it looks for an ACPI handle associated with the hotplug controller or parent PCI buses, walks up toward the root bridge, and evaluates `OSHP` until one succeeds or the root is reached.

Ejectability checks require `_ADR` and either `_EJ0` or a true `_RMV`. `acpi_pci_check_ejectable()` verifies that the candidate handle is directly under the PCI bus bridge handle before calling the ejectability helper. `acpi_pci_detect_ejectable()` walks one namespace level below a bus handle and stops when an ejectable child is found.

## Dependencies
The file depends on ACPI core APIs, PCI ACPI root discovery, host bridge helpers, PCI hotplug infrastructure, and module parameters. It exports symbols used by hotplug implementations outside this file.

## Integration Points
SHPCHP and other hotplug code can call `acpi_get_hp_hw_control_from_firmware()` before managing hardware. ACPI hotplug glue uses ejectability logic to decide whether to expose ACPI PCI slots to user space. The debug module parameter enables verbose messages for these common helpers.

## Risks
The OSHP search up the ACPI hierarchy is explicitly noted as suspect relative to the PCI Firmware Specification. If `_OSC` state or `native_shpc_hotplug` is wrong, the OS may incorrectly claim or refuse hotplug control. Ejectability detection depends on firmware methods and can miss nonstandard firmware behavior.

## Test/Build Signals
Build signals include ACPI and PCI hotplug symbols resolving when `CONFIG_ACPI` is enabled. Runtime signals include log messages indicating SHPC control gained or refused, correct detection of ejectable slots, and successful hotplug slot exposure only for eligible ACPI children.
