# Research: sources/linux/drivers/pci/hotplug/Kconfig

## Purpose
`Kconfig` declares the PCI hotplug configuration menu and the build-time feature switches for native, ACPI, CompactPCI, platform-specific, and architecture-specific hotplug drivers.

## Important APIs/Data Structures
This is Kconfig metadata rather than C code. Important symbols include `HOTPLUG_PCI`, `HOTPLUG_PCI_ACPI`, `HOTPLUG_PCI_ACPI_AMPERE_ALTRA`, `HOTPLUG_PCI_ACPI_IBM`, `HOTPLUG_PCI_CPCI`, `HOTPLUG_PCI_CPCI_GENERIC`, `HOTPLUG_PCI_SHPC`, `HOTPLUG_PCI_POWERNV`, `HOTPLUG_PCI_RPA`, `HOTPLUG_PCI_RPA_DLPAR`, and `HOTPLUG_PCI_S390`.

## Control Flow
The top-level `menuconfig HOTPLUG_PCI` depends on `PCI && SYSFS` and opens the remaining hotplug options. Nested options add dependencies such as ACPI, x86 PCI BIOS, ARM SMCCC discovery, PowerNV EEH, pSeries EEH, or s390 64-bit. Help text describes when each driver should be selected and the module names for tristate drivers.

## Dependencies
The dependency graph connects hotplug driver availability to core PCI support, sysfs, ACPI, dock support, architecture features, and platform-specific subsystems. Some options are booleans, while others are tristates.

## Integration Points
The symbols defined here drive object selection in `drivers/pci/hotplug/Makefile` and conditionally compile code paths such as CompactPCI support in `pci_hotplug-objs` and ACPI helper inclusion under `CONFIG_ACPI`.

## Risks
Incorrect dependencies could allow unsupported driver builds or hide valid configurations. `HOTPLUG_PCI_ACPI` is a bool depending on `HOTPLUG_PCI=y`, so it cannot be a module independently of the core hotplug setting. Platform extension drivers depend on the ACPI hotplug core and may be unusable without matching firmware support.

## Test/Build Signals
Build signals are Kconfig visibility, valid dependency resolution in menuconfig/oldconfig, and Makefile object inclusion for selected symbols. Runtime signals are indirect: only drivers selected by these symbols should register hotplug slots or platform extension callbacks.
