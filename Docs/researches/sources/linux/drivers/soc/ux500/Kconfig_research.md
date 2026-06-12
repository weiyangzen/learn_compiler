# Research: sources/linux/drivers/soc/ux500/Kconfig

## Purpose
Defines the build-time option for ST-Ericsson Ux500 SoC bus identification support.

## Important APIs/Data Structures
The only symbol is `CONFIG_UX500_SOC_ID`, a boolean option named "SoC bus for ST-Ericsson ux500".

## Control Flow
Kconfig enables the option by default on `ARCH_U8500` and allows compile coverage under `COMPILE_TEST`. Selecting the option causes the corresponding object to be built through the local Makefile.

## Dependencies
Depends on `ARCH_U8500 || COMPILE_TEST`. The driver itself uses the SoC bus, but this Kconfig entry does not explicitly select `SOC_BUS`.

## Integration Points
Controls compilation of `ux500-soc-id.o`, which registers Ux500 ASIC identity and sysfs attributes. The option is part of the `drivers/soc/ux500` subtree.

## Risks
The help text refers to ARM RealView platforms even though the symbol is for ST-Ericsson Ux500, which can confuse maintainers or users. Because it does not select `SOC_BUS`, build coverage relies on broader architecture configuration satisfying required dependencies.

## Test/Build Signals
Build signals are `CONFIG_UX500_SOC_ID=y` producing `ux500-soc-id.o`, either on `ARCH_U8500` or through `COMPILE_TEST`.
