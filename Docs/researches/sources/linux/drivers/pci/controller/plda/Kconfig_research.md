# Research: sources/linux/drivers/pci/controller/plda/Kconfig

## Purpose
This Kconfig fragment defines configuration symbols for PLDA-based PCIe host controllers. It groups common PLDA host support with Microchip and StarFive host-controller options under a PCI-dependent menu.

## Important APIs/Data Structures
`PCIE_PLDA_HOST` is a hidden boolean common option that selects `IRQ_MSI_LIB`. `PCIE_MICROCHIP_HOST` is a tristate option depending on `PCI_MSI` and `OF`, selecting `PCI_HOST_COMMON` and `PCIE_PLDA_HOST`. `PCIE_STARFIVE_HOST` is a tristate option depending on `PCI_MSI`, `OF`, and either `ARCH_STARFIVE` or `COMPILE_TEST`, and selects `PCIE_PLDA_HOST`.

## Control Flow
Kconfig evaluation exposes the Microchip and StarFive prompts when dependencies are met. Selecting either visible driver selects the hidden common PLDA host support, which in turn ensures MSI library helpers are available.

## Dependencies
The menu itself depends on `PCI`. Both concrete drivers require device tree and MSI support. Microchip also selects generic host-common helpers. StarFive is limited to StarFive architectures unless compile-test coverage is requested.

## Integration Points
The symbols map directly to objects in the sibling `Makefile`: common `pcie-plda-host.o`, Microchip `pcie-microchip-host.o`, and StarFive `pcie-starfive.o`. The options integrate with the broader Linux PCI controller Kconfig tree.

## Risks
Because `PCIE_PLDA_HOST` is hidden and selected, missing selects in a new PLDA-based driver would omit common code. Tight `PCI_MSI` dependencies mean the visible drivers cannot be built in non-MSI configurations. The StarFive architecture guard may prevent broader build coverage unless `COMPILE_TEST` is enabled.

## Test/Build Signals
Useful build checks include enabling Microchip and StarFive as built-in and modules, with and without `COMPILE_TEST`, and verifying that the common PLDA object is linked whenever either concrete driver is selected.
