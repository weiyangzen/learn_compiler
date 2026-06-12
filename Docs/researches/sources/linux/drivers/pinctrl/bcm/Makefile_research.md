# Research: sources/linux/drivers/pinctrl/bcm/Makefile

## Purpose

This Makefile maps Broadcom pinctrl Kconfig symbols to driver object files. For this work item, it connects `CONFIG_PINCTRL_BCM281XX` to `pinctrl-bcm281xx.o`.

## Important APIs/data structures

- `obj-$(CONFIG_PINCTRL_BCM281XX) += pinctrl-bcm281xx.o` builds the BCM281xx driver when the Kconfig symbol is enabled.
- The file also maps other Broadcom pinctrl symbols, including BCM2835, BCM4908, BCM63xx variants, BRCMSTB, BCM2712, iProc GPIO, Cygnus mux, Northstar, NSP GPIO, NS2 mux, and NSP mux.
- It uses normal kernel kbuild `obj-*` assignment syntax.

## Control flow

After kernel configuration, kbuild expands each `obj-$(CONFIG_...)` line. Enabled built-in boolean symbols add their object to the built-in driver list; enabled tristate module symbols may build module objects depending on the symbol value. For `PINCTRL_BCM281XX`, the corresponding boolean Kconfig option adds `pinctrl-bcm281xx.o`.

## Dependencies

This file depends on symbols declared in `sources/linux/drivers/pinctrl/bcm/Kconfig` and `Kconfig.stb`. The object file names must match source files in the Broadcom pinctrl directory.

## Integration points

The Makefile is the build bridge between configuration and implementation. It is the direct build integration point for `pinctrl-bcm281xx.c` once `PINCTRL_BCM281XX` is enabled.

## Risks

A missing or misspelled object mapping would make a configured driver silently absent from the build. A stale mapping to a removed or renamed source file would fail the build. Since `PINCTRL_BCM281XX` is a bool symbol, its object is expected to be built-in when selected, matching the driver's `builtin_platform_driver_probe()` registration style.

## Test/build signals

The key signal is that enabling `CONFIG_PINCTRL_BCM281XX=y` produces compilation of `drivers/pinctrl/bcm/pinctrl-bcm281xx.o`. A broad compile-test configuration should also confirm that every listed object has a corresponding source file.
