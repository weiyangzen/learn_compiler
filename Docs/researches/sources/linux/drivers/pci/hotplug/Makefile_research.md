# Research: sources/linux/drivers/pci/hotplug/Makefile

## Purpose
`Makefile` maps PCI hotplug Kconfig symbols to kernel objects and composite driver object lists. It defines which hotplug implementations are built and in what link order.

## Important APIs/Data Structures
Important build variables include `obj-$(CONFIG_HOTPLUG_PCI)`, `obj-$(CONFIG_HOTPLUG_PCI_PCIE)`, `obj-$(CONFIG_HOTPLUG_PCI_ACPI)`, `pci_hotplug-objs`, `acpiphp-objs`, `pciehp-objs`, `shpchp-objs`, and platform-specific composite object lists such as `cpqphp-objs`, `ibmphp-objs`, `rpaphp-objs`, and `rpadlpar_io-objs`.

## Control Flow
Kbuild evaluates the `obj-*` lines to include drivers selected by Kconfig. Native drivers such as `pciehp`, CompactPCI variants, and `shpchp` are listed before `acpiphp`, allowing native hotplug drivers to bind first and ACPI hotplug to fall back. Conditional blocks add `cpci_hotplug_core.o` and `cpci_hotplug_pci.o` to the shared `pci_hotplug.o` when CompactPCI is enabled, and add `acpi_pcihp.o` when ACPI is enabled.

## Dependencies
The file depends on symbols declared in the hotplug Kconfig and elsewhere in PCI configuration. Composite objects depend on their corresponding source files and shared hotplug core symbols.

## Integration Points
This file ties the listed C sources into actual build artifacts. `acpiphp-objs` combines `acpiphp_core.o` and `acpiphp_glue.o`; `pci_hotplug-objs` conditionally includes `cpci_hotplug_core.o`, `cpci_hotplug_pci.o`, and `acpi_pcihp.o`; extension modules such as `acpiphp_ampere_altra.o` and `acpiphp_ibm.o` are linked after the ACPI hotplug core.

## Risks
Link order matters for native-versus-ACPI binding behavior and extension driver availability. Moving extension objects before `acpiphp` could break attention callback registration expectations. Conditional inclusion means a source file may compile only under a specific feature combination, so build coverage can miss stale code.

## Test/Build Signals
Build signals include expected `.o` inclusion for selected configs, successful composite object linkage, and module names matching Kconfig help text. Runtime signals include native hotplug drivers attempting to bind before ACPI fallback and extension modules loading after the ACPI hotplug core.
