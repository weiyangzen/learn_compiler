# Research: sources/linux/drivers/phy/socionext/Kconfig

## Purpose
This Kconfig file exposes the UniPhier PHY drivers for USB2, USB3, PCIe, and AHCI/SATA controllers. It controls which Socionext PHY objects are compiled and what core subsystems are selected for each feature.

## Important APIs/Data Structures
The important symbols are `PHY_UNIPHIER_USB2`, `PHY_UNIPHIER_USB3`, `PHY_UNIPHIER_PCIE`, and `PHY_UNIPHIER_AHCI`. Each is a tristate option gated by `ARCH_UNIPHIER || COMPILE_TEST` and `OF && HAS_IOMEM`, and each selects `GENERIC_PHY`; USB2 also selects `MFD_SYSCON`.

## Control Flow
There is no runtime flow. Build-time selection enables the corresponding Makefile objects. PCIe defaults to `PCIE_UNIPHIER`, and AHCI defaults to `SATA_AHCI_PLATFORM`, tying PHY availability to controller options when those controllers are selected.

## Dependencies
The file depends on device tree, MMIO support, and the generic PHY framework. The USB2 option explicitly depends on syscon support because the driver writes parent syscon registers rather than a private MMIO block.

## Integration Points
These symbols are consumed by `drivers/phy/socionext/Makefile`. They also integrate indirectly with UniPhier controller drivers that reference PHY phandles from device tree.

## Risks
Defaulting PCIe/AHCI PHY options from controller symbols can surprise minimal builds by adding PHY modules automatically. USB3 is one user-facing option but builds both HS and SS PHY drivers, so disabling it removes both halves of USB3 PHY support.

## Test/Build Signals
Configuration tests should verify that each symbol can be set to `m` or `y` under `COMPILE_TEST` with OF and HAS_IOMEM. Expected object inclusion is `phy-uniphier-usb2.o`, both USB3 HS/SS objects, `phy-uniphier-pcie.o`, and `phy-uniphier-ahci.o`.
