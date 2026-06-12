# Research: sources/linux/drivers/pinctrl/cix/Kconfig

## Purpose
This Kconfig fragment defines Cix Sky1 pinctrl build options. It separates a hidden reusable base driver from the visible SoC-specific Sky1 driver option.

## Important APIs/Data Structures
`PINCTRL_SKY1_BASE` is a tristate helper selecting `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GENERIC_PINCONF`, and `REGMAP`. `PINCTRL_SKY1` is the user-visible tristate that depends on `ARCH_CIX || COMPILE_TEST` and `HAS_IOMEM`, then selects the base symbol.

## Control Flow
When `PINCTRL_SKY1` is enabled, Kconfig selects `PINCTRL_SKY1_BASE`, making the shared base implementation available. The base symbol is hidden and not selected directly by users.

## Dependencies
The visible driver depends on Cix architecture support or compile-test coverage plus MMIO support. The base driver depends on generic pinctrl/pinmux/pinconf helpers and regmap selected by Kconfig.

## Integration Points
The Cix Makefile maps `PINCTRL_SKY1_BASE` to `pinctrl-sky1-base.o` and `PINCTRL_SKY1` to the SoC-specific object. The base C file exports `sky1_base_pinctrl_probe()` for that SoC-specific driver.

## Risks
If the SoC-specific driver is enabled without the base symbol, link failures would occur, so the `select PINCTRL_SKY1_BASE` relationship is critical. Compile-test coverage depends on `HAS_IOMEM`, matching the base driver's MMIO register access.

## Test/Build Signals
Build with `CONFIG_PINCTRL_SKY1=m` or `y` should also build `pinctrl-sky1-base.o`. Kconfig validation should confirm the option is reachable on Cix platforms and under `COMPILE_TEST` when `HAS_IOMEM` is set.
