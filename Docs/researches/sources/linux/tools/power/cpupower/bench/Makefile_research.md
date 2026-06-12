# Research: sources/linux/tools/power/cpupower/bench/Makefile

## Purpose

This Makefile builds and installs the `cpufreq-bench` microbenchmark as a subcomponent of cpupower.

## Important APIs and Data Structures

It consumes parent-provided `MAKELEVEL`, `OUTPUT`, `STATIC`, `CFLAGS`, `LDFLAGS`, `confdir`, install directories, and quiet variables. Objects are `main.o`, `parse.o`, `system.o`, and `benchmark.o`, with static builds adding cpupower library objects.

## Control Flow

The file rejects standalone execution, sets output handling, compiles each C source with lib include paths and `DEFAULT_CONFIG_FILE`, links `cpufreq-bench`, installs the binary, plot/script helpers, README, and example config, and cleans local objects/binary.

## Dependencies

It depends on the parent cpupower build, libcpupower, libm, and the local benchmark sources and scripts.

## Integration Points

The parent Makefile calls it through `compile-bench` and `install-bench`, passing output and install directories.

## Risks

Standalone use intentionally fails. Static mode must keep relative object paths aligned with the parent output directory.

## Test and Build Signals

Signals include parent `make CPUFREQ_BENCH=true` producing `cpufreq-bench`, installed helper scripts/config, and successful clean removing only bench artifacts.
