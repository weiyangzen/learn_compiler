# Research: sources/linux/drivers/firmware/meson/Makefile

## Purpose
Builds the Amlogic secure monitor driver object.

## Important APIs/data structures
The rule is `obj-$(CONFIG_MESON_SM) += meson_sm.o`.

## Control flow
Kbuild includes the object when `MESON_SM` is enabled.

## Dependencies
Depends on Kconfig symbol expansion and surrounding kbuild.

## Integration points
Connects `meson_sm.c` to the kernel build.

## Risks
No local dependency detail; missing architecture dependencies would appear as compile errors.

## Test/build signals
Expected output is built-in code or `meson_sm.ko`.
