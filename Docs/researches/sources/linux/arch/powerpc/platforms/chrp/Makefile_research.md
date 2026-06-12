# Research: sources/linux/arch/powerpc/platforms/chrp/Makefile

## Purpose
Declares which CHRP platform objects are always built and which are conditional on SMP or NVRAM support. It is the build manifest for the CHRP directory.

## Important APIs/Data Structures
The key declarations are `obj-y += setup.o time.o pegasos_eth.o pci.o`, `obj-$(CONFIG_SMP) += smp.o`, and `obj-$(CONFIG_NVRAM:m=y) += nvram.o`. These lines define the link-time shape of the CHRP platform code.

## Control Flow
Kbuild evaluates the object lists after Kconfig resolution and includes the matching translation units in the architecture image. `setup.o` and `pci.o` are unconditional, while `smp.o` and `nvram.o` appear only when their configuration guards are satisfied.

## Dependencies
Depends on the CHRP Kconfig symbol set to make the directory active at all, and on standard kbuild conditional expansion rules. The conditional `NVRAM:m=y` form reflects legacy support for code that can be linked when NVRAM support is built-in or modular in compatible ways.

## Integration Points
Connects the directory’s source files to the rest of the PowerPC architecture image. The object list mirrors the machine description in `setup.c`, the time hooks in `time.c`, and optional support modules like `nvram.c`.

## Risks
An incorrect object list can leave registered machine hooks unresolved even though the source files exist. Because this file is tiny, most risk is from silent omission of a platform unit rather than logic errors within the file itself.

## Test/Build Signals
The main signal is that kbuild produces the expected `.o` files and final linkage includes CHRP machine support. Configuration matrix builds with and without `CONFIG_SMP` and NVRAM support verify the conditional object selection.
