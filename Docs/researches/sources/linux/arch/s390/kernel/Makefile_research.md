# Research: sources/linux/arch/s390/kernel/Makefile

## Purpose
This Makefile assembles the s390 kernel object set and applies per-file instrumentation and optimization overrides for fragile low-level code paths.

## Important APIs/data structures
The important “APIs” are kbuild variables: `obj-y`, `obj-$(CONFIG_...)`, `always-$(KBUILD_BUILTIN)`, and per-object flag overrides such as `CFLAGS_REMOVE_*`, `GCOV_PROFILE_early.o`, `KCOV_INSTRUMENT_early.o`, `UBSAN_SANITIZE_early.o`, and `KASAN_SANITIZE_*`. It also pulls in the nested `diag/` and `vdso/` directories.

## Control flow
Kbuild evaluates configuration symbols, then selects which s390 objects and subdirectories to compile and link. It strips tracing from sensitive startup/unwind code, disables selected sanitizers for very early files, disables sibling-call optimization for stack walkers, and conditionally includes optional subsystems like crash dump, audit, BPF, kprobes, cpacf sysfs, and cert store.

## Dependencies
It depends on the global kernel kbuild system and configuration namespace. It also encodes knowledge of which source files cannot safely tolerate tracing, KASAN, GCOV, KCOV, or UBSAN in this architecture.

## Integration points
This file integrates every kernel source in `arch/s390/kernel/`, controls when the `diag` subdirectory is entered, and determines whether optional features like `crash_dump.o`, `cpacf.o`, `audit.o`, and `cert_store.o` exist in a given build.

## Risks
Incorrect flag overrides here can produce boot failures or unusable diagnostics, especially for `early.o`, unwinders, and stack walkers. Because this file disables some analysis/instrumentation on purpose, regressions in low-level code may become harder to catch automatically.

## Test/build signals
This file is itself a build signal: successful `arch/s390` compilation proves the object graph and per-file flags are coherent. The presence of explicit instrumentation opt-outs is also a clue that low-level runtime testing is important for startup, tracing, and unwinding behavior.
