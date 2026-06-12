# Research: sources/linux/drivers/pci/controller/dwc/pci-exynos.c

## Purpose
This file is the Samsung Exynos DesignWare PCIe host driver. It manages Exynos ELBI sideband registers, clocks, PHY, supplies, core reset, interrupt pulse handling, DBI access gating, link startup, and DesignWare host registration.

## Important APIs and Data Structures
`struct exynos_pcie` embeds `struct dw_pcie` and stores bulk clocks, one PHY, and `vdd18`/`vdd10` regulators. `dw_pcie_ops` supplies sideband-aware DBI read/write, link-up, and start-link callbacks. `exynos_pcie_host_ops` provides host initialization. `exynos_pci_ops` restricts root-port own-config access to slot 0.

## Control Flow
Probe allocates state, gets PHY, enables all clocks, gets and enables regulators, stores driver data, and calls `exynos_add_pcie_port()`. Port setup requests the platform IRQ, sets MSI IRQ unavailable, assigns host ops, and calls `dw_pcie_host_init()`. Host init installs Exynos PCI ops, asserts reset, initializes/powers PHY, deasserts reset, and enables pulse IRQs. DBI access toggles ELBI sideband read/write enable bits around DesignWare DBI reads/writes. Resume re-enables regulators, re-runs host init, sets up RC, starts link, and waits for link.

## Dependencies
The driver depends on DesignWare host core, ELBI register resources supplied through DWC resource parsing, bulk clocks, one OF PHY, two regulators, platform IRQ, and compatible `samsung,exynos5433-pcie`.

## Integration Points
It integrates with Linux PCI through `dw_pcie_host_init()` and custom root config ops. Power management integrates with noirq system sleep ops. Interrupt handling acknowledges ELBI pulse interrupts but delegates PCI enumeration and MSI behavior to DWC host infrastructure, with MSI IRQ set to unavailable.

## Risks
DBI sideband enable/disable is required around all DBI accesses; missing it can cause silent config failures. Probe failure disables regulators and exits PHY, but host init owns PHY power sequencing. Suspend removes regulator/PHY state, so resume must fully rebuild core state. Only slot 0 root config is accepted, matching root port topology.

## Test and Build Signals
Built by `CONFIG_PCI_EXYNOS`, which selects `PCIE_DW_HOST`. Test signals include probe with clocks/regulators/PHY, root-port config access through sideband DBI, link-up detection, pulse IRQ acknowledgement, remove cleanup, and noirq suspend/resume.
