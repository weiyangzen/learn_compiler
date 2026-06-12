# Research: sources/linux/tools/perf/arch/powerpc/tests/arch-tests.c

## Purpose
- Defines the PowerPC architecture test suite registry for perf's test runner.

## Important APIs/Data Structures
- `arch_tests[]` is the NULL-terminated suite array.
- `suite__dwarf_unwind` is included only when `HAVE_DWARF_UNWIND_SUPPORT` is defined.

## Control Flow
- The array is compiled with optional DWARF unwind support and terminates with `NULL`.
- The generic test runner consumes the array sequentially.

## Dependencies
- Depends on `tests/tests.h` test suite definitions and `arch-tests.h` declaration.
- Depends on conditional build symbols for optional unwind coverage.

## Integration Points
- Registers PowerPC architecture tests with `perf test`.
- Links architecture-local unwind sample construction into the generic DWARF unwind suite.

## Risks
- Conditional compilation can hide architecture coverage if `HAVE_DWARF_UNWIND_SUPPORT` is not set.
- The array must remain NULL-terminated for safe iteration.

## Test/Build Signals
- Build signal is successful PowerPC test binary linkage.
- Runtime signal is the DWARF unwind suite appearing on supported PowerPC builds.
