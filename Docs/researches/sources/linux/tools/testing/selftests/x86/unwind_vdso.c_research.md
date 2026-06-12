# Research: sources/linux/tools/testing/selftests/x86/unwind_vdso.c

## Purpose
Tests unwinding through vDSO and signal/trap frames so stack walkers can cross kernel-provided user mappings.

## Important APIs/Data Structures
Defines `struct unwind_state`, callback `trace_fn()`, `sigtrap()`, and `main()`, using local `helpers.h` and libc time/syscall functions.

## Control Flow
`main()` triggers vDSO calls and trap/signal paths, then uses an unwind callback to inspect frame progression. The SIGTRAP handler participates in creating a recoverable context for unwinding validation.

## Dependencies
Uses vDSO time functions, signal handling, helpers from x86 selftests, and unwinding/libgcc-style support implied by the build.

## Integration Points
Covers debug/unwind metadata and stack layout for vDSO calls and signal transitions.

## Risks
Unwinder behavior depends on compiler flags, frame pointers/unwind tables, libc/vDSO implementation, and signal timing.

## Test/Build Signals
Passing means the expected frames are observed without unwind failure; build must link any required unwind support.
