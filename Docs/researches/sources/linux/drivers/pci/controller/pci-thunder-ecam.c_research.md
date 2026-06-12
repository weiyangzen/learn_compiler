# Research: sources/linux/drivers/pci/controller/pci-thunder-ecam.c

## Purpose
This file provides Cavium Thunder ECAM config-space quirks for nonstandard ThunderX PCIe devices. It wraps generic ECAM access to synthesize or repair Enhanced Allocation capability data, hide fixed BARs from normal sizing, and correct pass-2 high address bits.

## Important APIs/data structures
The main exported object is `pci_thunder_ecam_ops`, a `struct pci_ecam_ops` with `pci_ecam_map_bus`, `thunder_ecam_config_read()`, and `thunder_ecam_config_write()`. Helper functions include `set_val()` for sub-dword extraction and `handle_ea_bar()` for constructing EA entries from BAR contents and sizing reads.

## Control flow
Reads first inspect header type and class revision. Pass-2 devices use `thunder_ecam_p2_config_read()` for selected EA Base[63:32] words so node bits are copied from the config-window resource. Older devices get emulated capability chain links and EA entries for fixed endpoint and bridge BARs, including special handling for NIC, TNS, and selected bridge devfns. If no quirk applies, the path falls back to `pci_generic_config_read()`.

Writes to normal BAR and SR-IOV BAR offsets are ignored because those BARs have fixed addresses. Other writes use `pci_generic_config_write()`.

## Dependencies
The code depends on Linux ECAM helpers, platform devices, Open Firmware matching, generic PCI config accessors, and `pci-host-common.h`. Parts of the file are compiled when Thunder ECAM support is enabled or when ACPI PCI quirks need the exported ECAM ops.

## Integration points
For device tree systems, the built-in platform driver matches `cavium,pci-host-thunder-ecam` and passes `pci_thunder_ecam_ops` to `pci_host_common_probe()`. For quirk users, `pci_thunder_ecam_ops` is available as a global ECAM operations table.

## Risks
The quirk logic hard-codes device IDs, devfns, capability offsets, BAR offsets, and EA entry encodings, so it is tightly coupled to ThunderX hardware revisions. BAR sizing reads temporarily write all ones to real BAR locations before restoring them. Incorrect emulation can mislead PCI resource assignment because the driver deliberately hides fixed BAR behavior from the generic core.

## Test/build signals
Build signals include the `CONFIG_PCI_HOST_THUNDER_ECAM` and ACPI quirk guards, `builtin_platform_driver(thunder_ecam_driver)`, and the `pci_thunder_ecam_ops` definition. Runtime signals include successful enumeration behind `cavium,pci-host-thunder-ecam`, debug traces from `set_val()`, absence of BAR reassignment failures, and correct EA capability discovery by the PCI core.
