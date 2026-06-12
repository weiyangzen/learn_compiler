# Research: sources/linux/drivers/pinctrl/spacemit/Makefile

## Purpose

This Makefile connects the SpacemiT pinctrl Kconfig symbol to the driver object built by Kbuild.

## Important APIs/Data Structures

The only build rule is `obj-$(CONFIG_PINCTRL_SPACEMIT_K1) += pinctrl-k1.o`, which builds `pinctrl-k1.c` when the Kconfig symbol is enabled.

## Control Flow

There is no runtime flow. Kbuild expands the `obj-y` assignment when `CONFIG_PINCTRL_SPACEMIT_K1=y`; because the symbol is boolean, the object is built into the kernel rather than as a module.

## Dependencies

The Makefile depends on `sources/linux/drivers/pinctrl/spacemit/Kconfig` to define `CONFIG_PINCTRL_SPACEMIT_K1`. The object itself depends on the APIs included by `pinctrl-k1.c`.

## Integration Points

It is the build-system integration point for the SpacemiT K1/K3 pinctrl implementation.

## Risks

The Makefile is minimal. The primary risk is mismatch with Kconfig/help expectations around module support: with a bool symbol and `builtin_platform_driver`, this path builds in only.

## Test/Build Signals

The observable signal is whether `pinctrl-k1.o` appears in the build when `CONFIG_PINCTRL_SPACEMIT_K1=y` and is omitted otherwise.
