# Research: sources/linux/arch/parisc/math-emu/Makefile

## Purpose
- Defines the build composition for the PA-RISC floating-point emulation subsystem.
- Applies permissive warning settings needed by this imported legacy emulator code and conditionally adds the unimplemented-math emulation wrapper.

## Important APIs/Data Structures
- `ccflags-y` suppresses a large set of warnings, including implicit declarations, old-style definitions, missing prototypes, and parenthesis warnings.
- `obj-y` lists the always-built emulator objects such as `driver.o`, `decode_exc.o`, arithmetic operators, comparisons, square roots, conversions, and dispatch helpers.
- `obj-$(CONFIG_MATH_EMULATION)` adds `unimplemented-math-emulation.o` only when the kernel enables the old full-emulation path.
- `CFLAGS_REMOVE_fpudispatch.o = -Wimplicit-fallthrough` removes one warning flag from `fpudispatch.o` specifically.

## Control Flow
- Kbuild always compiles the base object list in `obj-y`, meaning the FRND and decode/dispatch support is present even when full math emulation is not selected.
- If `CONFIG_MATH_EMULATION` is enabled, Kbuild links in `unimplemented-math-emulation.o` on top of the always-built objects.
- Per-file flag customization strips the implicit-fallthrough warning from `fpudispatch.o` after the general warning policy is applied.

## Dependencies
- Depends on the surrounding PA-RISC Kbuild hierarchy and the existence of all listed `.c` sources.
- The object list references additional emulator files not included in this work item, such as `fpudispatch.o`, `frnd.o`, and single-precision arithmetic units.
- The warning policy reflects the coding style and prototypes used throughout the legacy emulator headers and bodies.

## Integration Points
- This file is the build bridge between kernel configuration and the math-emulation runtime entered from `driver.c`.
- Its object ordering determines which emulator routines are available to `fpudispatch` and to trap decoding in `decode_exc.c`.

## Risks
- The aggressive warning suppressions can hide real bugs when toolchains change, especially around implicit declarations and old-style definitions.
- A wrong object list would break opcode coverage at runtime even if the code still compiles.
- The comment notes that code beyond FRND targets very old PA-RISC CPUs, so configuration mistakes could link unsupported functionality into newer expectations.

## Test/Build Signals
- Build signals are successful compilation of the listed objects under modern compilers despite the legacy code style.
- Configuration signal is whether `CONFIG_MATH_EMULATION` pulls in `unimplemented-math-emulation.o`.
- Runtime confirmation comes from successful emulation of the opcodes covered by the listed objects when PA-RISC traps enter the emulator.
