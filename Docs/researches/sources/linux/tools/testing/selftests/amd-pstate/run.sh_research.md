# Research: sources/linux/tools/testing/selftests/amd-pstate/run.sh

## Purpose
Main amd-pstate kselftest shell runner that validates platform prerequisites, parses options, sources subtests, and dispatches basic, tbench, and gitsource modes.

## Important APIs/Data Structures
Defines environment/global variables, `scaling_name()`, CPU/governor helpers, `amd_pstate_all()`, `help()`, `parse_arguments()`, prerequisite checks, tool checks, `do_test()`, and dump cleanup functions.

## Control Flow
After sourcing subtest files, it parses command-line options, verifies x86 AMD hardware, cpufreq driver mode, root/sysfs/cpufreq availability, and required tools, computes `MAKE_CPUS`, cleans old outputs, runs the selected test through `tee`, and removes transient logs.

## Dependencies
Depends on `/proc/cpuinfo`, sysfs cpufreq policy files, perf, tbench/dbench for tbench mode, amd-pstate tracer, root permissions, and sourced `basic.sh`, `tbench.sh`, and `gitsource.sh`.

## Integration Points
Executed as the kselftest program for the `amd-pstate` target. It is the coordination layer for all amd-pstate workload scripts.

## Risks
The script changes governors system-wide and relies on restore paths after benchmark completion. Some variable names/messages have typos (`COMPARISON_TEST`, `Comprison`). Unquoted variables and `rm -rf` patterns operate in the current directory.

## Test/Build Signals
Skip conditions exit with code 4. Successful modes write CSV/PNG artifacts and return the selected subtest status through the pipeline.
