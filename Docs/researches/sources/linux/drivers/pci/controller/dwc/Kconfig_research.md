# Research: sources/linux/drivers/pci/controller/dwc/Kconfig

## Purpose
This Kconfig file declares the menu and feature symbols for DesignWare-based PCIe controllers. It separates common DesignWare core, host, endpoint, platform, and many SoC wrapper options, including the DRA7xx, Exynos, and i.MX drivers in this work item.

## Important APIs and Data Structures
Kconfig symbols are the primary interface. Core symbols include `PCIE_DW`, `PCIE_DW_DEBUGFS`, `PCIE_DW_HOST`, `PCIE_DW_EP`, and `PCIE_DW_PLAT`. Driver-facing symbols include `PCI_DRA7XX`, `PCI_DRA7XX_HOST`, `PCI_DRA7XX_EP`, `PCI_EXYNOS`, `PCI_IMX6`, `PCI_IMX6_HOST`, and `PCI_IMX6_EP`, along with many other DesignWare wrappers. `select` clauses pull in shared support such as `PCIE_DW_HOST`, `PCIE_DW_EP`, `PCI_HOST_COMMON`, `IRQ_MSI_LIB`, or SoC-specific helpers.

## Control Flow
Kconfig has configuration flow rather than runtime flow: enabling a host or endpoint wrapper selects the shared DesignWare core mode it needs. Dependencies constrain options by architecture, OF, PCI MSI, PCI endpoint support, PHY availability, and compile-test allowance.

## Dependencies
The file depends on the top-level `PCI` menu. Individual entries depend on combinations of architecture symbols, `OF`, `HAS_IOMEM`, `PCI_MSI`, `PCI_ENDPOINT`, `DEBUG_FS`, and SoC-specific symbols.

## Integration Points
The DWC `Makefile` consumes these symbols to include object files. Source files such as `pci-dra7xx.c`, `pci-exynos.c`, and `pci-imx6.c` use `IS_ENABLED()` checks and compile assumptions aligned with the symbols declared here.

## Risks
Incorrect `select` or `depends on` rules can produce drivers without required core support or hide valid compile-test coverage. Split host/endpoint symbols must keep selecting their common wrapper symbols, such as `PCI_IMX6` or `PCI_DRA7XX`, or Makefile object inclusion will not match intended support.

## Test and Build Signals
Build signals are Kconfig resolution and allmodconfig/allyesconfig coverage. Specific useful matrix points are `PCI_DRA7XX_HOST`/`EP`, `PCI_EXYNOS`, and `PCI_IMX6_HOST`/`EP` with their required `PCIE_DW_HOST` or `PCIE_DW_EP` selections.
