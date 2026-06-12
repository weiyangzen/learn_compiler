# Research: sources/linux/tools/testing/selftests/amd-pstate/tbench.sh

## Purpose
Implements the amd-pstate tbench benchmark workflow, collecting throughput, energy, and performance-per-watt metrics across governors.

## Important APIs/Data Structures
Defines `tbench_governors`, CSV helpers, cleanup helpers, `run_tbench()`, `parse_tbench()`, loop/gather/comparison helpers, `plot_png_tbench()`, and `amd_pstate_tbench()`.

## Control Flow
The workflow cleans previous tbench outputs, writes CSV headers if needed, backs up governors, for each governor starts the amd-pstate tracer and `tbench_srv`, runs `perf stat` around `tbench`, kills the server, waits for background jobs, parses tracer/perf logs, aggregates loops, plots PNGs, computes comparisons, restores governors, and removes transient logs.

## Dependencies
Depends on variables/functions from `run.sh`, tbench/tbench_srv, perf energy events, amd-pstate tracer output, bc, awk, sed, gnuplot, pidof, and sysfs governor writes.

## Integration Points
Sourced by `run.sh`; invoked for `tbench` or `all` modes.

## Risks
It kills `pidof tbench_srv` without narrowing to the instance it started. CSV/perf parsing is fragile to output format changes. The generated file name `tbench_perfromance.png` contains a typo but is part of current behavior.

## Test/Build Signals
Outputs `selftest.tbench.csv`, PNG graphs, and result logs. Runtime failures surface as command errors, missing parsed data, or invalid calculations.
