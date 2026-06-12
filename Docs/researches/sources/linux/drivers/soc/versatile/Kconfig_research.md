# Research: sources/linux/drivers/soc/versatile/Kconfig

## Purpose
Defines build options for ARM Versatile-family SoC bus identification drivers covering Integrator core modules and RealView platforms.

## Important APIs/Data Structures
Defines `CONFIG_SOC_INTEGRATOR_CM` and `CONFIG_SOC_REALVIEW`, both boolean symbols that select `SOC_BUS`.

## Control Flow
Each symbol is visible when its architecture is enabled or under `COMPILE_TEST`. Enabling a symbol causes the local Makefile to include the matching SoC identification driver object.

## Dependencies
`SOC_INTEGRATOR_CM` depends on `ARCH_INTEGRATOR || COMPILE_TEST`; `SOC_REALVIEW` depends on `ARCH_REALVIEW || COMPILE_TEST`. Both select SoC bus support.

## Integration Points
Controls compilation of `soc-integrator.o` and `soc-realview.o`, which register SoC bus devices and platform-specific sysfs attributes.

## Risks
The symbols are simple and built-in only; misconfigured architecture dependencies would prevent users from enabling platform SoC metadata. Any future modularization would need Kconfig type changes.

## Test/Build Signals
With the corresponding symbols enabled, kbuild should compile the matching object and include SoC bus support through `select SOC_BUS`.
