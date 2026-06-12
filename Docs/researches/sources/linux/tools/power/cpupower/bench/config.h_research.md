# Research: sources/linux/tools/power/cpupower/bench/config.h

## Purpose

`config.h` defines default constants and debug behavior for cpufreq-bench.

## Important APIs and Data Structures

Important macros include `GAUGECOUNT`, `SCHEDULER`, `PRIORITY_DEFAULT`, `PRIORITY_HIGH`, `PRIORITY_LOW`, and `dprintf`. Priority macros are derived from scheduler priority bounds for `SCHED_OTHER`.

## Control Flow

The header has no runtime control flow. It influences calibration defaults, process priority selection, and whether debug messages compile to `printf()` or no-ops.

## Dependencies

It assumes scheduler constants and functions are visible in including translation units and that `DEBUG` may be supplied by the parent Makefile.

## Integration Points

Benchmark parsing, system preparation, and calibration include this header for shared constants.

## Risks

`SCHED_OTHER` priority bounds are commonly zero, so HIGH/LOW may not create meaningful scheduling differences. Debug logging can change timing if enabled.

## Test and Build Signals

Signals include successful compilation in debug and non-debug builds, and priority option handling mapping to expected scheduler values.
