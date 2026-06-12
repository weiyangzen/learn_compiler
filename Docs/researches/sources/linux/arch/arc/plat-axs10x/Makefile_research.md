# Research: sources/linux/arch/arc/plat-axs10x/Makefile

## Purpose
This Makefile is the build hook that includes the AXS10x platform implementation when `CONFIG_ARC_PLAT_AXS10X` is enabled.

## Important APIs/data structures
- `obj-$(CONFIG_ARC_PLAT_AXS10X) += axs10x.o` is the only rule and is the key data point.

## Control flow
- During Kbuild evaluation, the object is added to the built-in archive only when the platform config symbol resolves to `y`.

## Dependencies
- Depends directly on the symbol defined in `plat-axs10x/Kconfig`.
- Supplies the `axs10x.c` machine-description and early-init code to the ARC platform build.

## Integration points
- This file is the bridge between configuration state and inclusion of the board support object.

## Risks
- There is no local logic here, so the main risk is configuration skew: the object will simply not build if the symbol is missing or renamed.

## Test/build signals
- The build signal is presence or absence of `axs10x.o` in the platform objects for ARC.
