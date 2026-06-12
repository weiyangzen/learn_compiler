# Research: sources/linux/arch/arm64/kernel/Makefile

## Purpose
- Defines how the ARM64 kernel directory is compiled and linked, including object membership, per-file compiler flags, and subdirectory dependencies.

## Important APIs/data structures
- `obj-y` and `obj-$(CONFIG_...)` lists declare which objects build for baseline, compat, tracing, EFI, ACPI, KEXEC, vDSO, and many other features.
- Per-object flags such as `CFLAGS_armv8_deprecated.o`, `CFLAGS_REMOVE_syscall.o`, `KASAN_SANITIZE_stacktrace.o`, and `KCOV_INSTRUMENT_entry-common.o` override instrumentation and optimization choices.
- Explicit dependencies on `vdso.so` and `vdso32.so` force wrapper assembly objects to wait for generated vDSO binaries.

## Control flow
- Kbuild evaluates config symbols, composes the final object lists, applies per-file flags, and then recurses into subdirectories such as `vdso`, `vdso32`, `pi`, and `probes`.

## Dependencies
- Depends on the global kernel Kbuild system, config symbols, and generated vDSO artifacts.

## Integration points
- This file is the build-time integration hub for the ARM64 kernel core directory.

## Risks
- Per-file instrumentation exclusions here are often correctness-driven rather than performance-driven; removing them can create recursion or broken noinstr behavior.
- Object ordering and inclusion control what features even exist in the final image, so small edits can have broad effects.

## Test/build signals
- The main signals are successful incremental and full ARM64 builds across different config combinations.
