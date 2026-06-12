# Research: sources/linux/tools/memory-model/scripts/runlitmushist.sh

## Purpose
`runlitmushist.sh` runs a stream of litmus tests in parallel and records their outputs through `runlitmus.sh`. It is the batch execution engine for initial, incremental, and comparison history scripts.

## Important APIs/Data Structures
The script reads litmus paths from stdin. It relies on `LKMM_JOBS` for concurrency and the rest of the `LKMM_*` environment for destination, timeout, herd options, process filtering already performed by callers, and hardware mode. It creates one temporary worker shell script per job and uses `hwfnseg` for the output suffix checked after each run.

## Control Flow
It sources `hwfnseg.sh`, verifies the `litmus` directory exists, writes a `runtest()` helper into each per-job script, appends input tests to worker scripts round-robin, then runs all worker scripts in the background and waits for them. Each helper invokes `scripts/runlitmus.sh $1`, checks for a missing `Observation` line in `$LKMM_DESTDIR/$1$2.out`, and prints `!!! Herd ...` diagnostics for failures, timeouts, or missing observations.

## Dependencies
Dependencies include bash, standard shell job control, `grep`, and `runlitmus.sh`. It also indirectly depends on herd/litmus tools and filesystem permissions in `LKMM_DESTDIR`.

## Integration Points
`initlitmushist.sh`, `newlitmushist.sh`, `checklitmushist.sh`, and `checkghlitmus.sh` feed this script computed test lists. It is responsible for converting those lists into actual `.out` artifacts.

## Risks
Parallel jobs can contend for CPU and I/O, and herd timeouts can produce partial or timeout outputs that later comparison scripts must classify. The script assumes newline-separated, shell-safe pathnames.

## Test/Build Signals
Success is a zero exit and corresponding `.litmus.out` files for all input tests. A practical validation is to feed a one- or two-line test list with `LKMM_JOBS=1` and inspect the generated destination files.
