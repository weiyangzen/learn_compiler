# Research: sources/linux/kernel/module/Makefile

## Purpose
This Makefile selects the object files that implement module support. It maps configuration symbols from `Kconfig` to the C files that make up the module loader subsystem.

## Important APIs/Data Structures
The file uses kbuild object variables: unconditional `obj-y` entries for `main.o`, `strict_rwx.o`, and `kmod.o`, plus conditional `obj-$(CONFIG_...)` entries for optional features. It also disables KCOV instrumentation for `main.o` with `KCOV_INSTRUMENT_main.o := n`.

## Control Flow
Kbuild always compiles core loader, strict RWX, and kmod request support when this directory participates. Optional objects are included only when the matching config is enabled: duplicate autoload tracking, decompression, signing, livepatch ELF persistence, tree lookup, kmemleak, kallsyms, procfs, sysfs, kdb, modversions, unload taint tracking, and stats.

## Dependencies
The Makefile depends on the kernel build system and configuration symbols from `kernel/module/Kconfig` plus subsystem symbols such as `DEBUG_KMEMLEAK`, `KALLSYMS`, `PROC_FS`, `SYSFS`, and `KGDB_KDB`.

## Integration Points
It is the build link between the module Kconfig surface and implementation files in this research set. `main.o` references many optional hooks declared in `internal.h`; this Makefile ensures real implementations or inline stubs are available.

## Risks
Incorrect object selection would cause unresolved symbols, dead code, or missing runtime features. Disabling KCOV for `main.o` intentionally avoids noisy coverage in stack-trace/slub paths, but also reduces coverage visibility for that large file.

## Test/Build Signals
The primary signal is successful kbuild linkage under combinations of module-related configs. Object inclusion can be inspected from build logs or by checking which optional files are compiled for a given `.config`.
