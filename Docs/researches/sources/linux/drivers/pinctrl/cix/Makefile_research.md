# Research: sources/linux/drivers/pinctrl/cix/Makefile

## Purpose
This Makefile maps Cix Sky1 pinctrl Kconfig symbols to Kbuild object files. It builds the common base implementation separately from the SoC-specific Sky1 data/driver object.

## Important APIs/Data Structures
The build entries are `obj-$(CONFIG_PINCTRL_SKY1_BASE) += pinctrl-sky1-base.o` and `obj-$(CONFIG_PINCTRL_SKY1) += pinctrl-sky1.o`.

## Control Flow
Kbuild includes `pinctrl-sky1-base.o` whenever the hidden base symbol is selected and includes `pinctrl-sky1.o` when the visible Sky1 driver option is enabled. The Kconfig relationship ensures the base object is available for the SoC-specific object.

## Dependencies
This file depends on the Cix Kconfig symbols and Kbuild object selection rules. It assumes the SoC-specific object uses exported symbols from the base object.

## Integration Points
`pinctrl-sky1-base.c` provides `sky1_base_pinctrl_probe()`, while `pinctrl-sky1.o` is expected to provide the Sky1 SoC pin tables and platform-driver binding.

## Risks
Removing or renaming either object without updating this file breaks the build. If the base object is modular while a consumer is built-in, Kconfig and link ordering must still keep symbol resolution valid.

## Test/Build Signals
Build with `CONFIG_PINCTRL_SKY1` enabled should compile both listed objects. A direct module/built-in build check verifies that `sky1_base_pinctrl_probe` resolves from the base object.
