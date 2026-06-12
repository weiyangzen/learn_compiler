# Research: sources/linux/arch/loongarch/pci/acpi.c

## Purpose
This file provides LoongArch ACPI PCI root-bridge enumeration and ECAM setup. It translates ACPI root information into Linux `pci_host_bridge` state, maps config space windows, adjusts host resources, and creates or reuses root buses.

## Important APIs/data structures
- `struct pci_root_info`: wraps `struct acpi_pci_root_info` plus a `struct pci_config_window *`.
- `pcibios_add_bus()`, `pcibios_root_bridge_prepare()`, `acpi_pci_bus_find_domain_nr()`.
- Root resource helpers: `acpi_release_root_info()`, `acpi_prepare_root_resources()`.
- ECAM mapping helpers: `arch_pci_ecam_create()`, `pci_acpi_setup_ecam_mapping()`.
- Main root scan entry: `pci_acpi_scan_root(struct acpi_pci_root *root)`.

## Control flow
- `pcibios_root_bridge_prepare()` attaches an ACPI companion to the bridge device and sets the NUMA node from the ECAM resource start address.
- `acpi_prepare_root_resources()` first asks generic ACPI code to probe root resources. If that succeeds and no `PCIH` override is present, it adjusts memory-resource windows by the upper MCFG address bits; otherwise ignored resources are removed.
- `pci_acpi_setup_ecam_mapping()` looks up the MCFG entry and ECAM ops. If lookup fails, it falls back to `loongson_pci_ecam_ops` and a default MCFG base.
- `arch_pci_ecam_create()` reserves the ECAM resource, ioremaps the config space, optionally runs ECAM init hooks, and publishes the config window.
- `pci_acpi_scan_root()` allocates per-root info, creates the ECAM mapping, prepares root ops, then either updates an existing root bus or creates a new ACPI root bus and claims/assigns resources before configuring child PCIe settings.

## Dependencies
- Generic ACPI PCI core, PCI ECAM, and resource-list helpers.
- LoongArch-specific ECAM defaults from `asm/pci.h` and `asm/loongson.h`.
- NUMA mapping helper `pa_to_nid()`.

## Integration points
- ACPI boot flows call this file to instantiate LoongArch PCI host bridges.
- The resulting `pci_config_window` feeds low-level config-space accesses and domain numbering.
- Resource adjustments account for Loongson-specific MCFG high-address encoding.

## Risks
- Fallback ECAM assumptions are platform-specific; if firmware tables are wrong and fallback values also mismatch hardware, config-space access will fail.
- Resource-window rewriting based on upper MCFG bits is subtle and easy to regress.
- The file handles both existing-bus reuse and new-bus creation, so partial initialization failures can leak complexity.

## Test/build signals
- Runtime signals: successful ACPI PCI root discovery, ECAM mapping messages, and correct bus/resource enumeration.
- Diagnostic signals: explicit errors for ECAM conflicts, ioremap failures, or mapping failures.
