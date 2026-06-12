# Research: sources/linux/drivers/pinctrl/nomadik/Makefile

## Purpose

This Makefile connects Nomadik and ABx500 Kconfig symbols to the object files built by kbuild. It is the build integration point for the common ABx500 core, AB8500/AB8505 data providers, and Nomadik SoC pinctrl drivers.

## Important APIs/data structures

- `obj-$(CONFIG_PINCTRL_ABX500) += pinctrl-abx500.o` builds the common ABx500 GPIO/pinctrl driver.
- `obj-$(CONFIG_PINCTRL_AB8500) += pinctrl-ab8500.o` builds AB8500 SoC data.
- `obj-$(CONFIG_PINCTRL_AB8505) += pinctrl-ab8505.o` builds AB8505 SoC data.
- `obj-$(CONFIG_PINCTRL_NOMADIK) += pinctrl-nomadik.o` builds the common Nomadik pinctrl driver.
- `obj-$(CONFIG_PINCTRL_STN8815)` and `obj-$(CONFIG_PINCTRL_DB8500)` add SoC-specific Nomadik tables.

## Control flow

kbuild evaluates each `obj-y` or `obj-m` expansion from the corresponding config symbol. Because these symbols are bool in the listed Kconfig file, selected entries are normally built into the kernel rather than as modules. The common ABx500 object can be built with either or both chip data objects depending on configuration.

## Dependencies

The Makefile depends on the Kconfig symbols declared in the same directory and on source files with matching names. The AB8500 and AB8505 data objects depend on declarations in `pinctrl-abx500.h` and are only useful with `pinctrl-abx500.o`.

## Integration points

This file integrates the directory with the larger Linux pinctrl build. It also determines whether the real `abx500_pinctrl_ab8500_init()` and `abx500_pinctrl_ab8505_init()` functions are linked, matching the conditional prototypes/stubs in `pinctrl-abx500.h`.

## Risks

If a chip-specific object is omitted while DT contains its compatible string, the common probe may call an empty init stub and report invalid SoC data. If the common object is omitted, chip data objects are not useful. The Makefile itself has no ordering logic beyond object inclusion, so dependency correctness is left to Kconfig.

## Test/build signals

Build signals include object inclusion matching each Kconfig selection, no unresolved references for enabled AB8500/AB8505 init functions, and no duplicate symbols when both chip data files are enabled. A minimal compile-test matrix should cover ABX500 alone, ABX500 plus AB8500, ABX500 plus AB8505, and both chip data files together.
