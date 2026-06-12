# Research: sources/linux/drivers/pci/controller/cadence/pcie-sg2042.c

## Purpose
This file implements the Sophgo SG2042 Cadence PCIe host wrapper. It mainly supplies SG2042-specific config-space access rules and ASPM quirks, then delegates initialization to the legacy Cadence host code.

## Important APIs and Data Structures
Two `pci_ops` tables are defined: `sg2042_pcie_root_ops` uses 32-bit generic config read/write for root-bus accesses, while `sg2042_pcie_child_ops` uses normal generic config access for child buses. Probe creates a `cdns_pcie_rc`, sets broken ASPM L0s/L1 quirk flags, initializes PHYs, and calls `cdns_pcie_host_setup()`.

## Control Flow
Probe allocates a host bridge, installs root and child ops, initializes `rc` and embedded `pcie`, enables runtime PM without callbacks, initializes PHYs, and invokes Cadence host setup. On setup failure it disables PHYs. Remove converts the stored `struct cdns_pcie` back to `struct cdns_pcie_rc`, disables the host, and powers down PHYs. Noirq suspend/resume only disables and re-enables PHYs.

## Dependencies
The driver depends on common Cadence host/core code, platform resources consumed by `cdns_pcie_host_setup()`, runtime PM helpers, PHY framework, and OF compatible `sophgo,sg2042-pcie-host`.

## Integration Points
It integrates with Linux PCI through a host bridge whose root-bus and child-bus config operations differ. `cdns_pci_map_bus()` still performs the Cadence mapping, while SG2042 controls access width through PCI generic read/write functions.

## Risks
The file comment states root-port access must be 4-byte aligned; using the wrong ops can break config reads/writes. ASPM L0s/L1 are forcibly hidden by quirk flags; removing that can expose hardware link-state issues. Runtime PM is marked active with no callbacks, so power sequencing is limited to wrapper and PHY operations.

## Test and Build Signals
Build requires SG2042 wrapper Kconfig plus Cadence host support. Runtime validation should check root-port config accesses with 32-bit operations, child config accesses with byte/word/dword operations, ASPM capability masking, link enumeration, remove cleanup, and noirq suspend/resume.
