# Research: sources/linux/drivers/pci/controller/dwc/pcie-tegra194-acpi.c

## Purpose
This file provides ACPI ECAM quirks for Tegra194 PCIe host controllers. It adapts a single firmware ECAM window into Tegra-specific config, iATU, and DBI subregions and programs outbound iATU entries for non-root-bus configuration transactions.

## Important APIs and Data Structures
`struct tegra194_pcie_ecam` stores the config, iATU, and DBI bases derived from `cfg->win`. `tegra194_acpi_init()` initializes that private state. `tegra194_map_bus()` implements config-space mapping. `tegra194_pcie_ops` is the exported `struct pci_ecam_ops` consumed by ACPI/ECAM host code.

## Control Flow
ECAM initialization allocates private state and splits the mapping into config base at `cfg->win`, iATU base at `cfg->win + SZ_256K`, and DBI base at `cfg->win + SZ_512K`. Mapping rejects buses outside the configured range. For the root bus, only slot 0 maps to DBI. For devices directly below the root bus, only slot 0 is accepted and iATU type CFG0 is programmed. Deeper buses use CFG1. The function programs outbound region 0 and returns `config_base + where`.

## Dependencies
The file depends on the generic PCI ECAM framework, ACPI PCI support, DesignWare iATU register definitions from `pcie-designware.h`, and generic config read/write helpers.

## Integration Points
The exported `tegra194_pcie_ops` is intended to be referenced by the Tegra ACPI host controller path. It integrates with `pci_config_window` private data, generic ECAM read/write, and DesignWare iATU programming macros.

## Risks
The subregion offsets are hard-coded and must match the ACPI-described aperture layout. Outbound iATU region 0 is reprogrammed on every non-root config mapping, relying on serialization by the PCI config access path. Slot filtering allows only the expected single-device hierarchy and would hide unsupported topologies.

## Test and Build Signals
Build signals include successful compilation with ACPI, PCI ECAM, and DesignWare definitions. Runtime signals are correct root-port DBI access, successful CFG0/CFG1 transactions through programmed iATU, and absence of phantom devices on invalid slots or buses.
