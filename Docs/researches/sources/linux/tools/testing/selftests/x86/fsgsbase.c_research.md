# Research: sources/linux/tools/testing/selftests/x86/fsgsbase.c

## Purpose
This 64-bit x86 selftest exercises FS/GS base and selector behavior across direct FSGSBASE instructions, `arch_prctl`, LDT/GDT interactions, context switches, threading, and ptrace.

## Important APIs/Data Structures
Key state includes signal jump buffers, `have_fsgsbase`, shared scratch memory, futex synchronization, `set_thread_area` state, and ptrace register offsets. Helpers read/write FS/GS bases, load GS selectors, validate GS values, and coordinate remote-thread base changes.

## Control Flow
`main()` first tests ptrace GS/base behavior before LDT setup, probes FSGSBASE instruction availability with `SIGILL`, installs `SIGSEGV` handling, validates multiple GS base values, tests `mov %0,%gs` with and without scheduling, creates a worker thread for cross-thread switching scenarios, then runs ptrace write/read tests.

## Dependencies
It requires x86_64, `arch_prctl`, `modify_ldt`/`set_thread_area` behavior, pthreads, futexes, ptrace, signal handling, and scheduler affinity.

## Integration Points
The x86 Makefile builds this as `fsgsbase_64`. It uses `helpers.h` for signal handler setup and Linux user-reg structures for ptrace validation.

## Risks
The test intentionally explores fragile segment states that can fault. CPU and kernel FSGSBASE enablement changes affect expected paths.

## Test/Build Signals
The program emits detailed `[OK]`, `[FAIL]`, and `[WARN]` messages and exits nonzero when `nerrs` is set. FSGSBASE support is reported at runtime.
