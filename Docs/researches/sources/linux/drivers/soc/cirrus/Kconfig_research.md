# Research: sources/linux/drivers/soc/cirrus/Kconfig

## Purpose
Defines the Cirrus EP93xx SoC support option under `ARCH_EP93XX`.

## Important APIs/Data Structures
`EP93XX_SOC` is a boolean option that selects `SOC_BUS` and `AUXILIARY_BUS`, defaults to yes, and documents locked syscon register access for reset, pinctrl, and clock auxiliary devices.

## Control Flow
Kconfig enables compilation of the EP93xx SoC driver through the directory Makefile.

## Dependencies
Available only within `if ARCH_EP93XX`, so the driver is scoped to that SoC family.

## Integration Points
Controls `soc-ep93xx.o`, which registers SoC identity and auxiliary child controllers.

## Risks
If disabled, EP93xx clock/reset/pinctrl auxiliary devices may not be created. Missing `AUXILIARY_BUS` would break the child-device model, so it is selected here.

## Test/Build Signals
EP93xx configurations should include `EP93XX_SOC=y` and compile `soc-ep93xx.o`.
