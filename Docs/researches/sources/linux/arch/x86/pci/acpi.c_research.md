# Research: sources/linux/arch/x86/pci/acpi.c

## Purpose
This file is the x86 ACPI-facing PCI root-bridge implementation. It interprets firmware quirks around `_CRS`, `_SEG`, and E820 clipping, prepares host-bridge resources, optionally installs MMCFG mappings, scans ACPI-described PCI roots, provides IRQ-routing initialization, and contains the x86 policy for whether an external-facing PCIe device should be treated as removable or tunneled.

## Important APIs/Data Structures
- `struct pci_root_info` extends `struct acpi_pci_root_info` with x86 `pci_sysdata` and optional MMCFG bookkeeping.
- Global policy flags `pci_use_e820`, `pci_use_crs`, and `pci_ignore_seg` drive how firmware resources are interpreted.
- `pci_acpi_crs_quirks()` applies BIOS-year heuristics, DMI quirks, and kernel command-line overrides.
- `setup_mcfg_map()` and `teardown_mcfg_map()` manage ECAM/MMCONFIG registration for ACPI roots.
- `pci_acpi_root_prepare_resources()` decides whether to trust ACPI-provided root resources or fall back to hardware-probed/default ones.
- `pci_acpi_scan_root()` is the main root-bus creation/update path for ACPI PCI roots.
- `pci_acpi_init()` installs ACPI IRQ routing callbacks into the x86 PCI subsystem.
- `arch_pci_dev_is_removable()` and its helpers classify tunneled USB4/Thunderbolt PCIe devices.

## Control Flow
During initialization, `pci_acpi_crs_quirks()` sets resource-policy defaults based on BIOS age, DMI quirk tables, and `pci=` command-line flags. Later, when a root bridge is scanned, `pci_acpi_scan_root()` normalizes the segment if needed, validates multi-domain support, computes a NUMA node via `_PXM` or hardware fallback, and either updates an existing bus's `sysdata` or allocates a new `pci_root_info` and creates the root via `acpi_pci_root_create()`.

The root-ops structure connects `pci_acpi_root_init_info()`, `pci_acpi_root_release_info()`, and `pci_acpi_root_prepare_resources()` into ACPI root creation. `pci_acpi_root_prepare_resources()` first probes ACPI resources; if `pci_use_crs` is enabled it filters only the special PCI config I/O window at `0xCF8-0xCFF`, otherwise it discards ACPI windows entirely and repopulates the list from hardware-probed/default x86 root resources. When MMCONFIG is enabled, `setup_mcfg_map()` may insert ECAM coverage for the root. Separately, `pci_acpi_init()` installs ACPI IRQ hooks and optionally routes interrupts for all devices if `pci=routeirq` was requested.

## Dependencies
- ACPI core and PCI-ACPI glue from `linux/acpi.h` and `linux/pci-acpi.h`.
- DMI and firmware-node helpers for quirk selection and USB4 property lookup.
- x86 PCI state from `asm/pci_x86.h`, including `pci_root_ops`, `pci_probe`, and NUMA helpers.
- Root-resource fallback from `x86_pci_root_bus_resources()` and NUMA fallback from `x86_pci_root_bus_node()`, which are implemented in the local PCI support files.

## Integration Points
- Supplies the ACPI root-ops used by `acpi_pci_root_create()`.
- Coordinates with MMCONFIG/ECAM support through `pci_mmconfig_insert()` and `pci_mmconfig_delete()`.
- Feeds x86 `pci_sysdata` into created root buses and later into `pcibios_root_bridge_prepare()`.
- Hooks ACPI IRQ enable/disable handlers into the generic x86 PCI initialization path.
- Uses local x86 hardware-probed root-resource information when firmware `_CRS` data is disabled or ignored.

## Risks
- The file encodes policy compromises for broken firmware. Incorrect DMI matching or BIOS-year heuristics can either trust bad `_CRS` data or discard good windows.
- Segment handling is delicate: forcing `_SEG` to zero on quirky systems can hide topology errors, while strict domain handling can skip valid bridges on kernels without multi-domain support.
- The removable/tunneled-device heuristic blends firmware properties and hard-coded Intel PCI IDs; it can misclassify hardware if future devices do not follow those conventions.
- MMCFG insertion is non-fatal on failure, so systems can limp along without extended config-space access, which is easy to miss without explicit diagnostics.

## Test/Build Signals
- Build-time presence depends on `CONFIG_ACPI` in the x86 PCI Makefile.
- Runtime logs from `pci_acpi_crs_quirks()` report whether ACPI host-bridge windows and E820 clipping are being used or ignored.
- Successful root creation, MMCFG insertion, and IRQ-hook installation are the main integration signals.
- The fallback debug/info messages around missing `_PXM`, ignored windows, domain rejection, and `pci=routeirq` behavior are key observability points.
