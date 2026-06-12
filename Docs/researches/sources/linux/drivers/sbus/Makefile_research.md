# Research: sources/linux/drivers/sbus/Makefile

## Purpose
Routes the SBUS miscellaneous character-driver directory into the kernel build.

## Important APIs/Data Structures
The Kbuild rule is `obj-$(CONFIG_SBUSCHAR) += char/`.

## Control Flow
When `CONFIG_SBUSCHAR` is enabled, Kbuild descends into `drivers/sbus/char` and evaluates its Kconfig-selected objects.

## Dependencies
Depends on the top-level `CONFIG_SBUSCHAR` symbol and the `char/` subdirectory.

## Integration Points
This is the build integration point for SPARC/SBUS character drivers such as openprom, envctrl, flash, display7seg, uctrl, BBC I2C, and Oracle DAX.

## Risks
Disabling `CONFIG_SBUSCHAR` excludes the entire subdirectory regardless of individual driver symbols. A missing subdirectory rule would make the child Kconfig selections ineffective at build time.

## Test/Build Signals
Build with `CONFIG_SBUSCHAR=y` and verify the `char/` directory is entered; build with it disabled and verify no SBUS character objects are compiled from this subtree.
