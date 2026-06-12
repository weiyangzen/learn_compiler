# Research: sources/linux/drivers/soc/versatile/Makefile

## Purpose
Maps Versatile-family SoC bus Kconfig symbols to their implementation objects.

## Important APIs/Data Structures
Contains two kbuild object assignments: `obj-$(CONFIG_SOC_INTEGRATOR_CM) += soc-integrator.o` and `obj-$(CONFIG_SOC_REALVIEW) += soc-realview.o`.

## Control Flow
There is no runtime flow. Kbuild includes each object when its controlling boolean symbol is enabled.

## Dependencies
Depends on the neighboring Kconfig definitions and the standard kbuild `obj-*` mechanism.

## Integration Points
Links Integrator and RealView SoC identification drivers into the kernel build when selected.

## Risks
The file is straightforward; maintenance risk is limited to keeping object names synchronized with source filenames and Kconfig symbols.

## Test/Build Signals
Build with `CONFIG_SOC_INTEGRATOR_CM=y` and/or `CONFIG_SOC_REALVIEW=y` and verify the corresponding `.o` files are compiled.
