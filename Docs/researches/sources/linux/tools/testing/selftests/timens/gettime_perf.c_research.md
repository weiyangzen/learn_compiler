# Research: sources/linux/tools/testing/selftests/timens/gettime_perf.c

## Purpose
Measures clock_gettime overhead with and without a time namespace to catch large performance regressions.

## Important APIs/Data Structures
Uses dynamically resolved function pointers, `clock_gettime`, raw syscall variants, `dlopen/dlsym` style support via `-ldl`, and simple per-clock timing loops.

## Control Flow
Fills function pointers, measures selected clock ids outside and inside a time namespace, and prints timing comparisons rather than validating strict functional offsets.

## Dependencies
Depends on `timens.h`, libc/vDSO clock_gettime entry points, syscall clock_gettime, and dynamic loader support.

## Integration Points
Marked `TEST_GEN_PROGS_EXTENDED` in the timens Makefile, so it is a diagnostic/performance helper rather than a core correctness test.

## Risks
Performance output is environment-sensitive and not a stable CI pass/fail threshold. Missing vDSO symbols can reduce what is measured.

## Test/Build Signals
Build signal is extended target compilation; runtime signal is printed per-clock latency data.
