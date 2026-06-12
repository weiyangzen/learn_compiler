# Research: sources/linux/drivers/soc/litex/Makefile

## Purpose
This Makefile builds the LiteX SoC Controller driver when configured.

## Important APIs and Data Structures
The only rule is `obj-$(CONFIG_LITEX_SOC_CONTROLLER) += litex_soc_ctrl.o`.

## Control Flow
Kbuild includes the controller object according to the Kconfig tristate value.

## Dependencies
It depends on the `CONFIG_LITEX_SOC_CONTROLLER` symbol from the sibling Kconfig.

## Integration Points
The rule integrates `litex_soc_ctrl.c` into the kernel or module build.

## Risks
The SPDX tag comment uses the same nonstandard underscore spelling as the Kconfig file, which may affect automated license checks.

## Test and Build Signals
Build with the symbol set to `m` and `y` should produce the module or built-in object respectively.
