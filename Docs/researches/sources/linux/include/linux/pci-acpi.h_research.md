# Research: sources/linux/include/linux/pci-acpi.h

## Purpose
Declares integration points between PCI and ACPI, including root bridge creation, PM notifiers, MCFG lookup, ACPI companion setup, slot/hotplug helpers, EDR, and PCI-specific DSM constants.

## Important APIs/Data Structures
With `CONFIG_ACPI`, the header declares PM notifier helpers, `acpi_pci_root_get_mcfg_addr()`, `pci_mcfg_lookup()`, `acpi_find_root_bridge_handle()`, `acpi_pci_get_bridge_handle()`, `struct acpi_pci_root_info`, and `struct acpi_pci_root_ops`. It also declares root resource probing/creation, bus add/remove, companion setup/cleanup, slot and hotplug helpers, `pci_acpi_dsm_guid`, DSM function numbers, EDR notifier hooks, and companion lookup hooks.

## Control Flow
Bridge handle helpers walk from a PCI device or bus to the root or bridge device and return the ACPI handle. Many functions compile to empty stubs when their feature configuration is disabled. Root creation uses ops callbacks for initialization, resource preparation, and release.

## Dependencies
Includes `linux/acpi.h` and references PCI bus/device/root structures, resources, ECAM ops, GUIDs, and ACPI device handles.

## Integration Points
PCI host bridge enumeration, ACPI MCFG ECAM setup, runtime/system power management, slot enumeration, ACPI hotplug, EDR, and ACPI companion association use this header.

## Risks
Virtual buses can lack `pbus->self`, so bridge handle lookup may return NULL. Feature-gated stubs can hide missing functionality at build time; callers must tolerate no-op behavior. Root resource preparation must match firmware descriptions.

## Test/Build Signals
Build coverage should include ACPI, non-ACPI, PCI, ACPI slot, hotplug, EDR, and MCFG quirk configurations. Runtime signals include root bus enumeration, MCFG resource mapping, ACPI PM notifications, slot/hotplug events, and DSM query behavior.
