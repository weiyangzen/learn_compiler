# Research: sources/linux/drivers/soc/Makefile

## Purpose
Defines which vendor SoC driver subdirectories are descended into by kbuild and under which configuration symbols.

## Important APIs/data structures
The important constructs are `obj-y` and `obj-$(CONFIG_...)` assignments. Most vendor directories are always visited with `obj-y`; some legacy or architecture-scoped directories are conditional, such as `atmel/`, `tegra/`, `gemini/`, and `samsung/`.

## Control flow
During kbuild, enabled objects and subdirectories from this file are appended to the built-in or module traversal. Per-vendor Makefiles then decide individual objects based on their own config symbols.

## Dependencies
Depends on kbuild and the corresponding Kconfig symbols. It assumes listed subdirectories exist and contain valid Makefiles.

## Integration points
Pairs with `drivers/soc/Kconfig`: Kconfig exposes options and this Makefile routes compilation into matching vendor directories. It is the build entry point for Apple, Aspeed, Amlogic, Broadcom, Qualcomm, and others.

## Risks
Unconditional `obj-y` directory traversal can expose build errors inside a vendor directory even when no object is selected there. Missing or stale conditionals can prevent configured drivers from building.

## Test/build signals
Signals are kbuild traversal and link output for configured SoC drivers. `make drivers/soc/` and architecture defconfig builds validate this file.
