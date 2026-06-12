# Research: sources/linux/drivers/pinctrl/spear/Makefile

## Purpose

This Makefile maps SPEAr pinctrl Kconfig symbols to Kbuild objects.

## Important APIs/Data Structures

The Makefile always adds `pinctrl-spear.o` through `obj-y` when this directory is built. It conditionally adds `pinctrl-plgpio.o`, `pinctrl-spear3xx.o`, and SoC-specific objects based on `CONFIG_PINCTRL_SPEAR_PLGPIO`, `CONFIG_PINCTRL_SPEAR3XX`, `CONFIG_PINCTRL_SPEAR300`, `CONFIG_PINCTRL_SPEAR310`, `CONFIG_PINCTRL_SPEAR320`, `CONFIG_PINCTRL_SPEAR1310`, and `CONFIG_PINCTRL_SPEAR1340`.

## Control Flow

There is no runtime flow. Kbuild includes objects according to enabled config symbols. `pinctrl-spear.o` provides common helpers consumed by SoC-specific drivers in this directory.

## Dependencies

The Makefile depends on SPEAr Kconfig symbols defined in the same directory. The listed common and PLGPIO objects depend on the Linux pinctrl, GPIO, regmap, and platform APIs.

## Integration Points

It integrates the listed `pinctrl-spear.c` and `pinctrl-plgpio.c` files with unlisted SoC-specific SPEAr pinctrl files. The common object must be available to those SoC files.

## Risks

The unconditional `obj-y += pinctrl-spear.o` relies on directory inclusion being gated by higher-level Kbuild/Kconfig. If the directory is built without SPEAr consumers, common code may still compile. Conditional SoC objects outside this subset are part of the build graph and can affect link behavior.

## Test/Build Signals

Build signals include `pinctrl-spear.o` always compiling for the directory, PLGPIO compiling when selected, and SoC-specific objects matching their Kconfig symbols.
