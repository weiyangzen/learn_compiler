# Research: sources/linux/drivers/gpib/ines/Makefile

## Purpose
This Makefile declares the INES GPIB driver object for kernel builds.

## Important APIs/data structures
The single build rule is `obj-$(CONFIG_GPIB_INES) += ines_gpib.o`, tying the source file to the `CONFIG_GPIB_INES` Kconfig option.

## Control flow
There is no runtime control flow. Kbuild includes `ines_gpib.o` when the configuration symbol is enabled as built-in or module.

## Dependencies
The rule depends on the surrounding kernel Kbuild system and a matching Kconfig definition for `CONFIG_GPIB_INES`.

## Integration points
It integrates `ines_gpib.c` into the GPIB driver subtree build. The resulting object depends on gpib_common, NEC7210 helper symbols, PCI support, and optionally PCMCIA support.

## Risks
The Makefile does not express object-level dependencies; missing Kconfig selects for gpib_common/nec7210 support would appear as compile or link failures elsewhere.

## Test/build signals
`CONFIG_GPIB_INES=m` should produce `ines_gpib.ko`; `CONFIG_GPIB_INES=y` should link the object into the kernel image.
