# Research: sources/linux/drivers/pci/controller/mobiveil/Kconfig

## Purpose
This Kconfig fragment defines the configuration symbols for Mobiveil-based PCIe controller support. It separates the common Mobiveil core, host support, NXP Layerscape Gen4 integration, and generic Mobiveil AXI platform integration.

## Important APIs and Data Structures
The important symbols are `PCIE_MOBIVEIL`, `PCIE_MOBIVEIL_HOST`, `PCIE_LAYERSCAPE_GEN4`, and `PCIE_MOBIVEIL_PLAT`. `PCIE_MOBIVEIL_HOST` selects `IRQ_MSI_LIB` and the common core. The platform-specific symbols select host support.

## Control Flow
Kconfig has declarative dependency flow rather than runtime control flow. Enabling either `PCIE_LAYERSCAPE_GEN4` or `PCIE_MOBIVEIL_PLAT` pulls in `PCIE_MOBIVEIL_HOST`, which in turn pulls in the common Mobiveil object and MSI IRQ library support.

## Dependencies
The menu depends on `PCI`. Host support depends on `PCI_MSI`. Layerscape Gen4 depends on `ARCH_LAYERSCAPE` or `COMPILE_TEST`; the generic platform driver depends on `ARCH_ZYNQMP` or `COMPILE_TEST`, `OF`, and `PCI_MSI`.

## Integration Points
The symbols drive `mobiveil/Makefile` object selection. They determine whether the common CSR/window helpers, shared host layer, Layerscape wrapper, or generic platform wrapper are compiled.

## Risks
Both visible platform drivers require `PCI_MSI`, so INTx-only test builds cannot select them. `PCIE_MOBIVEIL` and `PCIE_MOBIVEIL_HOST` are bool helper symbols without user prompts, so they are only enabled through platform selections. Incorrect dependencies here would produce link errors or silently omit needed MSI domain support.

## Test and Build Signals
Build validation includes configuring `COMPILE_TEST` with `PCIE_LAYERSCAPE_GEN4` or `PCIE_MOBIVEIL_PLAT` and confirming the selected objects compile. Runtime validation is indirect through the platform drivers that depend on these symbols.
