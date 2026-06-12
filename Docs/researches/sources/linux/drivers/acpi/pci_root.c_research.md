# Research: sources/linux/drivers/acpi/pci_root.c

## Purpose
Implements ACPI PCI root bridge discovery, `_OSC` negotiation, root resource parsing, and host-bridge creation/removal for ACPI-described PCI, PCIe, and CXL host bridges.

## Important APIs/Data Structures
Key exported helpers are `acpi_is_root_bridge()`, `acpi_pci_find_root()`, `acpi_get_pci_dev()`, `acpi_pci_probe_root_resources()`, and `acpi_pci_root_create()`. The file consumes `struct acpi_pci_root`, `struct acpi_pci_root_info`, and `struct pci_host_bridge`, and it defines `_OSC` capability/control decoding tables for PCIe and CXL.

## Control Flow
`acpi_pci_root_init()` registers the scan handler. `acpi_pci_root_add()` evaluates `_SEG`, derives the downstream bus range from `_CRS` or `_BBN`, captures `_CBA`, identifies bridge type from HID, negotiates OS control through `_OSC`, scans the PCI namespace with `pci_acpi_scan_root()`, optionally disables ASPM, wires PM/hotplug notifiers, and adds devices. `acpi_pci_root_create()` is the lower-level bridge constructor: it prepares ACPI resources, validates/remaps them, creates the root bus, propagates granted native-control bits into `pci_host_bridge`, powers children with `_ADR`, scans child buses, and installs a release hook.

## Dependencies
Depends on ACPI scan/core APIs, PCI root-bus creation, MCFG lookup via `acpi_pci_root_get_mcfg_addr()` and downstream ECAM logic, DMAR hotadd hooks, ACPI hotplug helpers, resource tree management, and architecture-specific I/O-space remapping support.

## Integration Points
This is the central bridge between ACPI namespace devices (`PNP0A03`, `PNP0A08`, `ACPI0016`) and Linux PCI enumeration. `_OSC` results directly control whether native hotplug, AER, PME, LTR, DPC, and CXL error reporting stay in firmware or move to the OS. Resource probing feeds `pci_create_root_bus()`.

## Risks
Firmware bugs in `_CRS`, `_BBN`, `_OSC`, or `_CBA` can degrade enumeration, ASPM policy, or resource ownership. The file deliberately tolerates optional or partially granted `_OSC` control, so subtle platform/firmware mismatches may surface later as missing native services rather than immediate probe failure.

## Test/Build Signals
Runtime signals include `PCI Root Bridge [...]`, `_OSC:` decoded capability/control logs, resource conflict warnings, and successful child-bus creation. Build-time integration is through `acpi_pci_root_init()` and exported helpers consumed by ACPI/PCI architecture code.
