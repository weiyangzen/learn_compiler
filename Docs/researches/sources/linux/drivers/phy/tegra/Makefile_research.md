# Research: sources/linux/drivers/phy/tegra/Makefile

## Purpose
This Makefile builds Tegra PHY drivers, including the XUSB pad controller aggregate and the Tegra194/Tegra234 P2U PHY object.

## Important APIs/Data Structures
`obj-$(CONFIG_PHY_TEGRA_XUSB)` builds `phy-tegra-xusb.o`, whose parts include `xusb.o` and SoC-specific `xusb-tegra*.o` files selected by architecture symbols. `obj-$(CONFIG_PHY_TEGRA194_P2U)` builds `phy-tegra194-p2u.o`.

## Control Flow
There is no runtime control flow. Kbuild composes `phy-tegra-xusb.o` from conditional subobjects and includes P2U as a direct object when configured.

## Dependencies
It depends on Tegra PHY Kconfig symbols and SoC architecture symbols such as `CONFIG_ARCH_TEGRA_124_SOC`, `CONFIG_ARCH_TEGRA_186_SOC`, and related variants.

## Integration Points
The aggregate XUSB driver supports multiple Tegra SoCs, while P2U is a standalone platform driver for PCIe UPHY lanes.

## Risks
Several architecture symbols map to shared implementation files, such as Tegra132 using Tegra124 code and Tegra194/Tegra234 using Tegra186 code; wrong mapping changes platform behavior broadly.

## Test/Build Signals
Builds with XUSB enabled should show the correct SoC-specific subobject list. Builds with `CONFIG_PHY_TEGRA194_P2U` should compile `phy-tegra194-p2u.o`.
