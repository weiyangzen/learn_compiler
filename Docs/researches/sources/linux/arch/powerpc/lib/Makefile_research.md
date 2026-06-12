# Research: sources/linux/arch/powerpc/lib/Makefile

## Purpose
This makefile defines which PowerPC library objects are built from `arch/powerpc/lib`, and which compiler or sanitizer settings must be overridden for low-level runtime patching and interrupt-path code.

## Important APIs/Data Structures
The important "interfaces" here are kbuild variables: `obj-y`, `obj64-y`, `always-*`, `CFLAGS_*`, `CFLAGS_REMOVE_*`, `KASAN_SANITIZE_*`, and `KCSAN_SANITIZE_*`. They decide object inclusion, per-object flags, and whether instrumentation is safe.

## Control Flow
Build selection is almost entirely config-driven. Core files such as `code-patching.o`, `feature-fixups.o`, and `pmem.o` are always included. `copy_32.o`/`div64.o`/`crtsavres.o` are gated by `CONFIG_PPC32`, while many 64-bit helpers collect under `obj64-y` and are appended only when `CONFIG_PPC64` is enabled. Spinlock implementation switches between `qspinlock.o` and `locks.o` depending on `CONFIG_PPC_QUEUED_SPINLOCKS`.

## Dependencies
The file depends on kernel kbuild semantics and config symbols such as `CONFIG_PPC64`, `CONFIG_PPC_BOOK3S_64`, `CONFIG_SMP`, `CONFIG_KASAN`, `CONFIG_FTR_FIXUP_SELFTEST`, and `CONFIG_FUNCTION_ERROR_INJECTION`.

## Integration Points
It ties the listed assembly/C sources into the architecture library, wires optional selftests (`test-code-patching.o`, `feature-fixups-test.o`), and disables unsafe instrumentation for runtime text patching and restart-table code.

## Risks
Incorrect config gating would silently omit architecture helpers or enable sanitizers on code that runs in real mode, NMI context, or self-modifies executable text. The linker note for `crtsavres.o` also shows toolchain-version sensitivity.

## Test/Build Signals
`code-patching.o` and `feature-fixups.o` are built with no stack protector, no ftrace flags, and no KASAN/KCSAN. `restart_table.o` explicitly disables KASAN. `CONFIG_CODE_PATCHING_SELFTEST` and `CONFIG_FTR_FIXUP_SELFTEST` add local validation objects, which is the strongest built-in signal that these files are expected to be exercised at boot.
