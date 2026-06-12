# Research: sources/linux/arch/parisc/kernel/Makefile

## Purpose
Describes which PA-RISC kernel objects are built for the current configuration and which files have special compiler-flag handling.

## Important APIs/Data Structures
The important build-facing items are the object selections `head.o`, `cache.o`, `pacache.o`, `setup.o`, `pdt.o`, `traps.o`, `time.o`, `irq.o`, `syscall.o`, `entry.o`, `sys_parisc.o`, `firmware.o` and the `CFLAGS_REMOVE_*` adjustments that keep tracing or warning flags off sensitive low-level objects.

## Control Flow
Kbuild evaluates this file declaratively. The unconditional `obj-y` list sets the baseline PA-RISC kernel objects, and the `CONFIG_*` conditionals extend that list with SMP, PCI, audit, tracing, perf, kexec, and vDSO components as needed.

## Dependencies
This file depends on Kbuild, the `CONFIG_*` symbol space, and every PA-RISC source object named in its `obj-*` lists. Its output is consumed by the top-level kernel build system rather than by C code directly.

## Integration Points
This file is the main build integration point for the PA-RISC kernel subtree. It ties feature symbols like `CONFIG_AUDIT`, `CONFIG_FUNCTION_TRACER`, `CONFIG_KEXEC_CORE`, and vDSO selections to the specific source files that implement those facilities.

## Risks
Most risks are configuration drift and link composition issues rather than runtime logic. Dropping an object from the wrong conditional can still yield a linkable kernel that fails later because core arch features were omitted.

## Test/Build Signals
Signals are visible in build logs, linked object lists, and whether expected PA-RISC features appear in the final image for a given `CONFIG_*` set. The file itself has no runtime probes.
