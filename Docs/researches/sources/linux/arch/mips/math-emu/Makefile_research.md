# Research: sources/linux/arch/mips/math-emu/Makefile

## Purpose
- Defines the full MIPS software floating-point emulation object set, splitting always-linked objects from library-style helpers and optional debugfs support.

## Important APIs/Data Structures
- `obj-y` includes the main COP1 emulator, IEEE754 cores, scalar double/single operations, and `dsemul.o`.
- `lib-y` carries helper routines such as `dp_tlong.o`, `dp_flong.o`, and square-root helpers that are linked as part of the library set; `obj-$(CONFIG_DEBUG_FS)` adds `me-debugfs.o`.

## Control Flow
- Kbuild always compiles the emulation core, then conditionally appends debugfs instrumentation if enabled.

## Dependencies
- Controlled by the MIPS build system and floating-point emulation configuration; many C files in this directory are tightly coupled through `ieee754*.h`.

## Integration Points
- This makefile is the build graph for the software fallback used when no hardware FPU exists or when edge-case IEEE behavior must be emulated.

## Risks
- The split between `obj-y` and `lib-y` is subtle; moving a file to the wrong list can change linkage or availability of helpers unexpectedly.

## Test/Build Signals
- A good signal is successful linkage of FPU-less kernels and runtime execution of floating-point workloads without COP1 hardware.
