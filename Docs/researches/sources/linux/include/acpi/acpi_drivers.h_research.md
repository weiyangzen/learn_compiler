# Research: sources/linux/include/acpi/acpi_drivers.h

## Purpose
`acpi_drivers.h` collects Linux ACPI driver-facing constants and selected helper prototypes for fixed ACPI device IDs, PCI interrupt link management, PCI root scanning, and dock-station detection.

## Important APIs/data structures
The header defines ACPI/Linux HID strings such as `ACPI_POWER_HID`, `ACPI_PROCESSOR_OBJECT_HID`, `ACPI_SYSTEM_HID`, `ACPI_THERMAL_HID`, fixed button HIDs, video, bay, dock, EC, and SMBus IDs. It declares `acpi_irq_penalty_init()`, `acpi_pci_link_allocate_irq()`, `acpi_pci_link_free_irq()`, `acpi_get_pci_dev()`, `pci_acpi_scan_root()`, `pci_acpi_crs_quirks()`, and `is_dock_device()`.

## Control flow
The header itself has no executable flow. At runtime, PCI and dock code use the declared helpers after ACPI enumeration: interrupt-link code allocates or frees GSIs, PCI code maps ACPI handles to `struct pci_dev` or scans ACPI PCI roots, and dock code classifies ACPI devices when the dock driver is enabled.

## Dependencies
The file depends on ACPICA `acpi_handle`, Linux `struct pci_bus` and `struct pci_dev` declarations, `struct acpi_device` from ACPI bus definitions, and build symbols such as `CONFIG_PCI`, `CONFIG_X86`, and `CONFIG_ACPI_DOCK`.

## Integration points
Linux ACPI drivers use these HIDs for matching fabricated or firmware-provided ACPI devices. PCI integration connects ACPI namespace objects with Linux PCI buses/devices and interrupt routing. Dock support integrates with ACPI hotplug and device classification.

## Risks
The HID strings are externally visible matching keys; changing them breaks driver binding. Stub functions return benign values when features are disabled, so callers must not assume a non-`NULL` PCI device or positive dock result. PCI interrupt routing depends on trigger/polarity/name/GSI output parameters being valid.

## Test/build signals
Compile coverage should include `CONFIG_PCI` on/off, `CONFIG_X86` on/off, and `CONFIG_ACPI_DOCK` on/off. Runtime signals include successful ACPI PCI root discovery, interrupt link allocation/freeing, ACPI-to-PCI device lookup, and correct fixed-button/dock device matching.
