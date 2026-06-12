# Research: sources/linux/drivers/net/ethernet/allwinner/Makefile

## Purpose
This Makefile connects the Allwinner EMAC driver source to Kbuild.

## Important APIs and Data Structures
The single rule is `obj-$(CONFIG_SUN4I_EMAC) += sun4i-emac.o`.

## Control Flow
Kbuild compiles `sun4i-emac.o` when `CONFIG_SUN4I_EMAC` is built-in or modular. No object from this directory is built when the option is disabled.

## Dependencies
The rule depends on the Kconfig symbol declared in the sibling Kconfig file.

## Integration Points
The object contains the platform driver registered by `sun4i-emac.c` and becomes the `sun4i-emac` module when built as `m`.

## Risks
There is no composite object list, so any future split of the driver would require Makefile changes.

## Test and Build Signals
Kernel builds with `CONFIG_SUN4I_EMAC=m` should produce `sun4i-emac.ko`; built-in builds should link `sun4i-emac.o` into vmlinux.
