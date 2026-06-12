# Research: sources/linux/arch/x86/pci/mmconfig-shared.c

## Purpose
`mmconfig-shared.c` is the policy and bookkeeping layer for x86 ECAM/MMCONFIG. It discovers candidate ECAM windows from host-bridge quirks or ACPI MCFG, validates that firmware reserved them, maps them through the per-architecture backend, and supports hotplug insert/delete.

## Important APIs/data structures
- `LIST_HEAD(pci_mmcfg_list)`: authoritative ECAM region registry.
- `struct pci_mmcfg_region`: segment/bus-range/resource record shared by all backends.
- `pci_mmconfig_add()`, `pci_mmconfig_lookup()`, `pci_mmconfig_insert()`, `pci_mmconfig_delete()`: region lifecycle APIs.
- `pci_mmcfg_early_init()` / `pci_mmcfg_late_init()`: two-stage enablement.
- Host bridge probes for Intel E7520/945, AMD Fam10h, and Nvidia MCP55.

## Control flow
Early boot either probes known host bridges or parses ACPI MCFG. Candidate regions are sorted, overlap-trimmed, and then passed through reservation checks using old E820 heuristics early and ACPI motherboard resources later. If validation succeeds, `pci_mmcfg_arch_init()` installs the platform-specific ECAM backend and marks `pci_probe` as MMCONF. A late initcall inserts the ECAM resources into the iomem tree, and runtime helpers support adding/removing ECAM windows for hotplug bridges.

## Dependencies
It depends on ACPI table/resource walking, EFI memory-map inspection, DMI BIOS year checks, x86 E820 helpers, RCU list traversal, and the arch-specific `pci_mmcfg_arch_*` functions from `mmconfig_32.c` or `mmconfig_64.c`.

## Integration points
This file is the central handshake between firmware-described ECAM, x86 resource accounting, and the raw PCI extended-access backend. Hotplug host bridges call `pci_mmconfig_insert()` and `pci_mmconfig_delete()` here.

## Risks
Reservation validation is firmware-sensitive and intentionally heuristic for older machines. False positives expose arbitrary MMIO as PCI config space; false negatives disable ECAM and force slower or less capable probe paths.

## Test/build signals
Boot logs report discovered ECAM windows, reservation method, size reductions, and rejection reasons. `late_initcall(pci_mmcfg_late_insert_resources)` is the main build/init signal.
