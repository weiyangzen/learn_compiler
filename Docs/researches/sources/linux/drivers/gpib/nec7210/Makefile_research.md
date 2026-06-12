# Research: sources/linux/drivers/gpib/nec7210/Makefile

## Purpose
This Makefile builds the reusable NEC7210 GPIB controller support object.

## Important APIs/data structures
The build rule is `obj-$(CONFIG_GPIB_NEC7210) += nec7210.o`, controlled by `CONFIG_GPIB_NEC7210`.

## Control flow
There is no runtime flow. Kbuild includes `nec7210.o` when the NEC7210 support symbol is enabled.

## Dependencies
The object depends on the kernel build system, gpib_common headers, Linux I/O/IRQ APIs, and any board drivers that need NEC7210 helper exports.

## Integration points
INES and other NEC7210-compatible board drivers call exported symbols from `nec7210.o`; the Makefile makes that helper library available as a module or built-in object.

## Risks
If board drivers are enabled without `CONFIG_GPIB_NEC7210`, link failures will occur unless Kconfig selects this support correctly.

## Test/build signals
`CONFIG_GPIB_NEC7210=m` should produce `nec7210.ko`; built-in configurations should link the helper object before consumers.
