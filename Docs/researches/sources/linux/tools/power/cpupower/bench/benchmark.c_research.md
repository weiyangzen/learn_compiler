# Research: sources/linux/tools/power/cpupower/bench/benchmark.c

## Purpose

`benchmark.c` runs the core cpufreq governor benchmark by calibrating CPU load loops and comparing performance-governor timing with a configured governor.

## Important APIs and Data Structures

The public functions are `calculate_timespace()` and `start_benchmark()`. It uses `struct config`, timing from `get_time()`, governor changes through `set_cpufreq_governor()`, and the `ROUNDS()` macro from `benchmark.h`.

## Control Flow

Calibration times a fixed math workload and iteratively estimates a loop count for the requested load duration. The benchmark iterates rounds, sets `performance`, calibrates, runs sleep/load cycles, sets the configured governor, repeats the cycles, writes averages and percentage ratio, and increments sleep/load durations by configured steps.

## Dependencies

It depends on libm through `ROUNDS()`, cpupower benchmark system helpers, libc timing/sleep APIs, and writable cpufreq governor sysfs through libcpupower.

## Integration Points

It is invoked by bench `main.c` after configuration parsing and process/system preparation.

## Risks

Governor changes require privileges and available governors. Calibration assumes stable system load and timing; noisy systems can skew results. Division by `powersave_time` assumes measured work did not collapse to zero.

## Test and Build Signals

Signals include log rows with round/load/sleep/performance/powersave/percentage, visible progress when logging to a file, and clean abort when governor changes fail.
