# Research: sources/linux/drivers/pinctrl/microchip/Kconfig

## Purpose

This Kconfig fragment exposes Microchip pinctrl build options for PIC64GX GPIO2 and PolarFire SoC pinctrl drivers.

## Important APIs/Data Structures

- `config PINCTRL_PIC64GX` enables the PIC64GX GPIO2 pinctrl driver.
- `config PINCTRL_POLARFIRE_SOC` enables the PolarFire SoC IOMUX0 and MSSIO pinctrl drivers.
- `PINCTRL_PIC64GX` selects `GENERIC_PINCONF` and `REGMAP_MMIO`.
- `PINCTRL_POLARFIRE_SOC` selects `GENERIC_PINCTRL`.

## Control Flow

- Kconfig resolution first checks architecture or `COMPILE_TEST` eligibility and OF support.
- When `PINCTRL_PIC64GX` is true, the Makefile builds `pinctrl-pic64gx-gpio2.o`.
- When `PINCTRL_POLARFIRE_SOC` is true, the Makefile builds both `pinctrl-mpfs-iomux0.o` and `pinctrl-mpfs-mssio.o`.
- Selected generic pinctrl/regmap symbols ensure the driver code has required framework support.

## Dependencies

- Both options depend on `ARCH_MICROCHIP || COMPILE_TEST`.
- Both options depend on `OF`.
- The enabled source objects depend on Linux pinctrl and platform-driver infrastructure.

## Integration Points

- Architecture Kconfig or defconfig files choose these symbols to include Microchip pinctrl support.
- The adjacent Makefile maps each symbol to its driver object files.
- Device-tree compatible strings in the C files determine runtime binding after build selection.

## Risks

- `PINCTRL_POLARFIRE_SOC` builds two drivers under one symbol, so disabling or testing one independently is not available from this fragment.
- Missing `GENERIC_PINCONF` selection for PolarFire MSSIO may rely on broader pinctrl dependencies rather than being explicit here.
- `bool` symbols mean these drivers are built-in only when selected, not as loadable modules from this Kconfig fragment.

## Test/Build Signals

- Build signal: enabling `PINCTRL_PIC64GX` should compile `pinctrl-pic64gx-gpio2.o`.
- Build signal: enabling `PINCTRL_POLARFIRE_SOC` should compile `pinctrl-mpfs-iomux0.o` and `pinctrl-mpfs-mssio.o`.
- Configuration signal: both symbols should be selectable for Microchip architecture builds or all-architecture compile-test builds with OF.
