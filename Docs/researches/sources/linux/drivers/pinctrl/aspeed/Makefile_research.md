# Research: sources/linux/drivers/pinctrl/aspeed/Makefile

## Purpose

`Makefile` maps Aspeed pinctrl Kconfig symbols to the object files built by kbuild. It ensures common Aspeed pinctrl and pinmux objects are compiled when `CONFIG_PINCTRL_ASPEED` is enabled, and adds generation-specific objects for G4, G5, and G6 support.

## Important APIs and data structures

- `ccflags-y += -Woverride-init` adds a compiler warning flag for this directory, useful for large initializer tables where duplicate designated initializers can hide pin/function mistakes.
- `obj-$(CONFIG_PINCTRL_ASPEED) += pinctrl-aspeed.o pinmux-aspeed.o` builds the shared Aspeed pinctrl and pinmux implementation when the hidden common Kconfig symbol is selected.
- `obj-$(CONFIG_PINCTRL_ASPEED_G4) += pinctrl-aspeed-g4.o` builds G4-specific data/support.
- `obj-$(CONFIG_PINCTRL_ASPEED_G5) += pinctrl-aspeed-g5.o` builds G5-specific data/support.
- `obj-$(CONFIG_PINCTRL_ASPEED_G6) += pinctrl-aspeed-g6.o` builds G6-specific data/support.

## Control flow

There is no runtime control flow. During kbuild evaluation, each `obj-$()` assignment expands based on the corresponding Kconfig value. Generation-specific Kconfig symbols select the common `PINCTRL_ASPEED` symbol, so enabling any generation should include both common objects and the matching generation object.

## Dependencies

This file depends on Kconfig symbols defined in the adjacent `Kconfig`. The source filenames referenced here must exist in the same directory. The common objects depend indirectly on the Kconfig-selected pinctrl, pinmux, pinconf, syscon, and regmap infrastructure.

## Integration points

The Makefile integrates the Aspeed pinctrl directory with the kernel build system. It is the build counterpart to `Kconfig`: `PINCTRL_ASPEED` controls common compilation, and `PINCTRL_ASPEED_G4/G5/G6` control SoC-generation compilation. The `-Woverride-init` flag provides a build-time quality signal for the table-heavy Aspeed pinmux sources.

## Risks

- If a generation-specific symbol is enabled without `PINCTRL_ASPEED` being selected, the generation object would compile without common objects; the Kconfig file currently prevents this by selecting the common symbol.
- Missing or renamed source files would fail the build because object names are hard-coded.
- `-Woverride-init` can expose duplicate initializer warnings in table files; depending on the broader build's warning policy, new duplicates may become noisy or fail stricter builds.
- The Makefile does not include GPIO objects, matching the Kconfig statement that GPIO is provided separately.

## Test/build signals

Build validation should check that enabling `CONFIG_PINCTRL_ASPEED_G4`, `CONFIG_PINCTRL_ASPEED_G5`, or `CONFIG_PINCTRL_ASPEED_G6` builds `pinctrl-aspeed.o`, `pinmux-aspeed.o`, and the selected generation object. `COMPILE_TEST` builds should also exercise these paths. Duplicate designated initializers should trigger `-Woverride-init` warnings during compilation, which is useful feedback for pin table edits.
