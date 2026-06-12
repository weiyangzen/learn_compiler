# Research: sources/linux/tools/power/cpupower/bench/main.c

## Purpose

`main.c` is the command-line entry point for `cpufreq-bench`, merging defaults, config files, and CLI overrides before running the benchmark.

## Important APIs and Data Structures

It defines `long_options`, `usage()`, and `main()`. It operates on `struct config` returned by `prepare_default_config()` and updates fields such as output, sleep/load times, CPU, governor, priority, cycles, rounds, step sizes, and verbosity.

## Control Flow

Startup allocates default config, loops through `getopt_long()` options, applies each override or loads a config file, optionally prints the final configuration, calls `prepare_user()`, `prepare_system()`, and `start_benchmark()`, then closes output and frees config.

## Dependencies

It depends on libc getopt, parser helpers, system helpers, benchmark execution, and default config file injection from the bench Makefile.

## Integration Points

This file is the user-facing bridge between shell options/config files and benchmark internals.

## Risks

Most numeric inputs are parsed with `sscanf()` without range checks. `strncpy(config->governor, optarg, 14)` can leave truncation behavior dependent on the destination's existing terminator.

## Test and Build Signals

Signals include `--help`, CLI overrides winning over defaults, config-file parsing, verbose configuration printing, and clean cleanup after benchmark completion.
