# Research: sources/linux/drivers/pci/controller/pci-thunder-pem.c

## Purpose
This file implements Cavium Thunder PEM host-bridge ECAM operations. It special-cases the PEM root bridge's own config-space access through PEM registers while using normal ECAM for devices behind the bridge, and it synthesizes missing capability and Enhanced Allocation data for the PEM bridge.

## Important APIs/data structures
`struct thunder_pem_pci` stores synthesized EA words and the mapped PEM register base. The central ECAM operation tables are `thunder_pem_ecam_ops` for ACPI quirk use and `pci_thunder_pem_ops` for device-tree platform probing. `thunder_pem_bridge_read()` and `thunder_pem_bridge_write()` implement the PEM bridge's nonstandard 64-bit config access mechanism.

## Control flow
Initialization maps a PEM register resource, computes the MSI-X/AER BAR location at a fixed offset from that resource, stores EA entry fragments in `cfg->priv`, and then lets common host probing continue. Config reads outside the bus range fail; reads on the root bus go through PEM bridge access; reads below the root bridge use generic ECAM. Bridge reads repair selected capability registers, MSI-X table/BBA registers, and EA entries.

Bridge writes merge byte and word writes into 32-bit register writes, avoid accidental write-one-to-clear status changes, force selected read-only-one fields, and then emit the address/data pair to `PEM_CFG_WR`. ACPI initialization can discover resources from firmware or synthesize and reserve legacy ranges when old firmware lacks explicit PEM resources.

## Dependencies
The driver depends on PCI ECAM, ACPI PCI root helpers, OF address/platform resources, bitfield helpers, 64-bit non-atomic I/O accessors, memory resource reservation, and `pci-host-common.h`. It also uses `../pci.h` for PCI internals shared by controller drivers.

## Integration points
The OF platform driver matches `cavium,pci-host-thunder-pem` and calls `pci_host_common_probe()`. ACPI quirk users consume `thunder_pem_ecam_ops`, whose `.init` callback is `thunder_pem_acpi_init()`. Both flows use the nonstandard `THUNDER_PCIE_ECAM_BUS_SHIFT` value.

## Risks
Root-bridge config access is not normal ECAM and depends on specific PEM register side effects. The write path must carefully preserve W1C and forced-one bits when widening sub-dword writes. ACPI legacy-resource synthesis embeds address formulas using segment, node, and PEM index assumptions. Incorrect EA synthesis can break MSI-X/AER BAR discovery or resource assignment.

## Test/build signals
Build signals include `CONFIG_PCI_HOST_THUNDER_PEM`, ACPI quirk guards, `builtin_platform_driver(thunder_pem_driver)`, and ECAM ops tables with custom `.init`. Runtime signals include resource reservation messages for legacy ACPI firmware, successful root bridge config reads through `PEM_CFG_RD`, correct MSI-X and EA capability visibility, and normal enumeration behind the PEM bridge.
