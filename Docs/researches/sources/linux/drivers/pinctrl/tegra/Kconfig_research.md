# Research: sources/linux/drivers/pinctrl/tegra/Kconfig

## Purpose
This Kconfig fragment defines the build-time configuration switches for NVIDIA Tegra pinctrl drivers. It separates the shared Tegra pinctrl core, individual Tegra SoC pinmux data drivers, and the Tegra XUSB pad controller.

## Important APIs/Data Structures
There are no C APIs or data structures in this file. The important symbols are `PINCTRL_TEGRA`, `PINCTRL_TEGRA20`, `PINCTRL_TEGRA30`, `PINCTRL_TEGRA114`, `PINCTRL_TEGRA124`, `PINCTRL_TEGRA210`, `PINCTRL_TEGRA186`, `PINCTRL_TEGRA194`, `PINCTRL_TEGRA234`, and `PINCTRL_TEGRA_XUSB`.

`PINCTRL_TEGRA` is a hidden bool that selects the generic `PINMUX` and `PINCONF` framework support. Each SoC-specific symbol selects `PINCTRL_TEGRA`. `PINCTRL_TEGRA_XUSB` defaults on for `ARCH_TEGRA` and selects `GENERIC_PHY`, `PINCONF`, and `PINMUX`.

## Control Flow
Configuration flow is declarative. Enabling any Tegra SoC pinctrl symbol causes the shared Tegra core symbol to be selected. Enabling a kernel for `ARCH_TEGRA` defaults the XUSB pad controller on.

The actual object selection is delegated to the sibling Makefile through matching `CONFIG_*` symbols.

## Dependencies
This fragment depends on top-level architecture and pinctrl Kconfig context. It selects framework symbols rather than depending on them, ensuring the required pinmux/pinconf infrastructure is built when Tegra pinctrl support is enabled.

## Integration Points
SoC Kconfig entries elsewhere can select the hidden per-SoC symbols. The Makefile consumes these symbols to compile `pinctrl-tegra.o`, per-SoC table objects, and `pinctrl-tegra-xusb.o`.

`PINCTRL_TEGRA_XUSB` integrates pinctrl with the generic PHY subsystem through `GENERIC_PHY`.

## Risks
The symbols are hidden bools, so integration relies on other Kconfig files selecting the right per-SoC option. A missing select can leave an otherwise supported device tree compatible without a driver object.

Because `PINCTRL_TEGRA_XUSB` has `def_bool y if ARCH_TEGRA`, Tegra builds may include it broadly. That is convenient for platform coverage but increases build surface for all Tegra configurations.

## Test/Build Signals
Useful build signals are `.config` entries for the relevant `CONFIG_PINCTRL_TEGRA*` symbols and the presence of selected object files in the pinctrl/tegra build.

Compile failures in pinmux, pinconf, or generic PHY symbols would point back to these `select` relationships.
