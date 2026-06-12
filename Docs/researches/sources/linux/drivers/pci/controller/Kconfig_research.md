# Research: sources/linux/drivers/pci/controller/Kconfig

## Purpose
This Kconfig file defines the PCI host/controller driver menu under `CONFIG_PCI`. It exposes SoC, platform, ACPI-quirk, and virtual host bridge drivers and sources vendor-specific controller families such as Cadence, DesignWare, Mobiveil, and PLDA.

## Important APIs and Data Structures
- The menu is `PCI controller drivers` and depends on `PCI`.
- Common helper symbols include `PCI_HOST_COMMON`, which selects `PCI_ECAM`, and controller framework selectors such as `PCIE_IPROC` and `PCIE_ROCKCHIP`.
- User-visible controller symbols include Aardvark, Altera, Apple, Aspeed, Broadcom, Cavium Thunder, Faraday, generic host, HiSilicon error, IXP4xx, Intel VMD, Loongson, Marvell EBU, MediaTek, Hyper-V interface, Tegra, R-Car/RZ, Rockchip, X-Gene, and Xilinx options.
- The file sources `drivers/pci/controller/cadence/Kconfig`, `dwc/Kconfig`, `mobiveil/Kconfig`, and `plda/Kconfig`.

## Control Flow
Kconfig exposes controller choices according to architecture, OF/ACPI, MSI, endpoint, and compile-test availability. Many host drivers select helper libraries such as `PCI_HOST_COMMON`, `PCI_BRIDGE_EMUL`, `IRQ_MSI_LIB`, `MFD_SYSCON`, or controller-family core symbols. Sourced submenus add more family-specific symbols after the generic controller list.

## Dependencies
Dependencies are architecture- and firmware-specific: examples include `ARCH_MVEBU`, `ARCH_APPLE`, `ARCH_RENESAS`, `ARCH_ROCKCHIP`, `ARM64`, `ACPI && PCI_QUIRKS`, `OF`, `PCI_MSI`, and `PCI_ENDPOINT`. `COMPILE_TEST` broadens build coverage for many drivers.

## Integration Points
Selections here drive `drivers/pci/controller/Makefile`. Controller drivers built from these symbols provide host bridge enumeration, ECAM or custom config access, MSI domains, endpoint modes, or ACPI MCFG quirks consumed by the PCI core.

## Risks
Controller drivers often need precise dependency expressions because they touch architecture resources, firmware bindings, MSI libraries, and endpoint frameworks. Over-broad `select` can force unavailable libraries; under-specified dependencies can break `COMPILE_TEST`. Sourced family menus must remain synchronized with the Makefile.

## Test and Build Signals
Validation should include menu visibility for representative architectures, `COMPILE_TEST` builds, MSI-enabled and MSI-disabled configurations, OF and ACPI variants, and allmodconfig/allnoconfig checks. Kconfig warnings about unmet direct dependencies are high-signal failures.
