# Research: sources/linux/tools/testing/selftests/powerpc/benchmarks/gettimeofday.c

## Purpose
Benchmarks `gettimeofday()` latency, typically exercising VDSO versus syscall behavior on PowerPC.

## Important APIs/Data Structures
Defines `test_gettimeofday` and calls it through `test_harness`; uses `struct timeval` and repeated `gettimeofday` calls.

## Control Flow
The test captures elapsed time around a fixed loop of `gettimeofday`, prints timing, and exits through the harness.

## Dependencies
Depends on libc time APIs and the PowerPC selftest `utils.h` harness.

## Integration Points
Part of the benchmark suite and useful for detecting regressions in timekeeping fast paths.

## Risks
Results are performance signals rather than functional assertions and can vary with clocksource, VDSO availability, and scheduler noise.

## Test/Build Signals
Build success creates `gettimeofday`; runtime success is harness pass plus printed benchmark timing.
