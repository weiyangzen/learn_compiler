# Research: sources/linux/tools/power/cpupower/bench/benchmark.h

## Purpose

`benchmark.h` declares the benchmark entry point and defines the synthetic CPU workload macro used for calibration and measurement.

## Important APIs and Data Structures

The key API is `void start_benchmark(struct config *config)`. The `ROUNDS(x)` macro performs repeated floating-point math using `pow()`, `sqrt()`, and `atan2()` to burn CPU time.

## Control Flow

Callers include this header, then call `start_benchmark()` with a populated `struct config`. The implementation expands `ROUNDS()` inside calibration and measurement loops.

## Dependencies

It depends on `struct config` being declared before use and on libm symbols being linked by the bench Makefile.

## Integration Points

The header binds `main.c` to `benchmark.c` and provides the common workload body.

## Risks

The macro multiplies `x` by 1000 and repeats expensive math, so large values can create long runtimes or overflow loop assumptions. As a macro, it is not type-safe and can evaluate expressions in surprising contexts.

## Test and Build Signals

Signals include successful bench link with `-lm` and measured load durations that roughly track requested microsecond values after calibration.
