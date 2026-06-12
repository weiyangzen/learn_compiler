# Research: sources/linux/drivers/soc/loongson/Kconfig

## Purpose
This Kconfig fragment defines Loongson-2 SoC support for the GUTS register block and the power management controller.

## Important APIs and Data Structures
`CONFIG_LOONGSON2_GUTS` is a tristate option depending on `LOONGARCH || COMPILE_TEST` and selecting `SOC_BUS`. `CONFIG_LOONGSON2_PM` is a boolean option depending on `LOONGARCH && OF` and `INPUT=y`.

## Control Flow
Kconfig exposes both options under Loongson-2 SoC drivers. The selected values control object inclusion in the sibling Makefile.

## Dependencies
GUTS needs SoC bus registration. PM needs LoongArch, device tree, and built-in input support for the power button device.

## Integration Points
The Makefile builds `loongson2_guts.o` and `loongson2_pm.o` according to these symbols. PM child population may support reboot and poweroff child nodes.

## Risks
`LOONGSON2_PM` is bool and depends on built-in input, so it cannot be built as a module and may be unavailable in modular input configurations. GUTS compile-test coverage does not validate Loongson hardware registers.

## Test and Build Signals
Configuration tests should verify dependency visibility. Build tests should compile GUTS in compile-test and PM in LoongArch OF configurations.
