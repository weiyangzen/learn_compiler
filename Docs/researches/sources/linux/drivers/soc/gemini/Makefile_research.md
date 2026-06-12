# Research: sources/linux/drivers/soc/gemini/Makefile

## Purpose
This Makefile always builds the Gemini SoC initialization object when the directory is included.

## Important APIs and Data Structures
The build rule is `obj-y += soc-gemini.o`.

## Control Flow
There is no local Kconfig conditional in this file. Kbuild includes `soc-gemini.o` unconditionally for this directory, and the C file performs its own runtime machine-compatible guard.

## Dependencies
The rule depends on higher-level build logic deciding when to descend into `drivers/soc/gemini`.

## Integration Points
It integrates `soc-gemini.c` into the kernel image so its `subsys_initcall` can run.

## Risks
Because the object is unconditional within the directory, runtime guards in `soc-gemini.c` are essential for multiplatform kernels.

## Test and Build Signals
The object should compile whenever the Gemini directory is built. Runtime on non-Gemini platforms should return early without side effects.
