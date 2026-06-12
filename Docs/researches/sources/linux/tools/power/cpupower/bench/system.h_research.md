# Research: sources/linux/tools/power/cpupower/bench/system.h

## Purpose

`system.h` declares the system interaction functions used by cpufreq-bench.

## Important APIs and Data Structures

It includes `parse.h` and declares `get_time()`, `set_cpufreq_governor()`, `set_cpu_affinity()`, `set_process_priority()`, `prepare_user()`, and `prepare_system()`.

## Control Flow

The header itself has no control flow; `main.c` and `benchmark.c` call these APIs during setup and measurement.

## Dependencies

It depends on `struct config` from `parse.h` and implementations in `system.c`.

## Integration Points

It is the narrow interface between benchmark logic and host/kernel configuration operations.

## Risks

The prototypes expose mutable `char *governor` even though callers generally pass string literals or config-owned buffers; const-correctness is weaker than ideal.

## Test and Build Signals

Signals include successful compilation of all bench objects and link-time resolution of the declared helpers.
