# Research: sources/linux/drivers/pci/controller/dwc/Makefile

## Purpose
This Makefile maps DesignWare PCIe Kconfig symbols to object files. It is the build glue that links the shared DesignWare core and SoC wrapper drivers into the kernel or modules.

## Important APIs and Data Structures
The important entries are `obj-$(CONFIG_PCIE_DW)` for `pcie-designware.o`, `obj-$(CONFIG_PCIE_DW_HOST)` for host core, `obj-$(CONFIG_PCIE_DW_EP)` for endpoint core, and wrapper mappings such as `obj-$(CONFIG_PCI_DRA7XX) += pci-dra7xx.o`, `obj-$(CONFIG_PCI_EXYNOS) += pci-exynos.o`, and `obj-$(CONFIG_PCI_IMX6) += pci-imx6.o`. It also has ACPI-specific conditional inclusion for drivers that provide MCFG quirks on ARM64.

## Control Flow
There is no runtime control flow. Build flow is conditional: Kconfig symbols choose which object files are compiled and linked. Some wrapper objects are keyed by shared symbols selected by host or endpoint options, allowing one source file to contain both modes.

## Dependencies
The Makefile depends on Kconfig symbols defined in `Kconfig` and elsewhere. The ACPI block depends on `CONFIG_ACPI`, `CONFIG_PCI_QUIRKS`, and `CONFIG_ARM64`.

## Integration Points
This file connects the DWC Kconfig to the C implementation files. The three researched DWC C files are included through `CONFIG_PCI_DRA7XX`, `CONFIG_PCI_EXYNOS`, and `CONFIG_PCI_IMX6`.

## Risks
If a common symbol like `PCI_IMX6` or `PCI_DRA7XX` is not selected by both host and endpoint Kconfig options, the combined source file will not build even though a mode-specific option is enabled. Conversely, building a wrapper without the matching core object can leave unresolved references.

## Test and Build Signals
The key signal is successful kernel builds for representative configs: DWC core only, host wrappers, endpoint wrappers, ACPI quirk builds, and the specific DRA7xx/Exynos/i.MX6 symbols. `make drivers/pci/controller/dwc/` under those configs would validate object wiring.
