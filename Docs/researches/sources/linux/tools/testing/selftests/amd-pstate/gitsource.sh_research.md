# Research: sources/linux/tools/testing/selftests/amd-pstate/gitsource.sh

## Purpose
Implements the amd-pstate git-source benchmark workflow, collecting performance, frequency, load, time, energy, and performance-per-watt metrics across governors.

## Important APIs/Data Structures
Defines globals for Git 2.15.1 source, governors, CSV helpers, cleanup/install functions, `run_gitsource()`, `parse_gitsource()`, loop/gather/comparison helpers, `plot_png_gitsource()`, and `amd_pstate_gitsource()`.

## Control Flow
The workflow cleans old outputs, downloads/extracts git source if absent, writes CSV headers, backs up governors, runs `make test` under `perf stat` and amd-pstate tracer for each governor/loop, parses tracer/perf/time logs, computes averages and comparisons, plots PNGs via gnuplot, restores governors, and cleans transient logs.

## Dependencies
Depends on variables and functions from `run.sh` (`SCRIPTDIR`, `OUTFILE_GIT`, `TRACER`, `PERF`, `MAKE_CPUS`, `LOOP_TIMES`, `TRACER_INTERVAL`, governor helpers), plus wget, tar, make, perf, bc, awk, sed, gnuplot, and network access for the Git archive.

## Integration Points
Sourced by `run.sh` and invoked for `gitsource` or `all` amd-pstate modes.

## Risks
It downloads a fixed external source archive and runs a heavyweight workload. CSV parsing assumes specific tracer column positions and perf output wording. Several variables are unquoted, so paths with spaces are unsafe.

## Test/Build Signals
Outputs `selftest.gitsource.csv`, result logs, and PNG graphs. Failures appear as missing logs, parse errors, failed downloads/builds, or nonzero commands propagated through the runner.
