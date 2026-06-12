# Research: sources/linux/tools/perf/scripts/python/bin/flamegraph-record

## Purpose

`flamegraph-record` is a convenience wrapper for recording call-graph perf data suitable for flame graph generation.

## Important APIs/Data Structures

It is a two-line Bash script invoking `perf record -g "$@"`.

## Control Flow

All user arguments are forwarded to `perf record` with call-graph collection enabled by `-g`.

## Dependencies

It depends on `/bin/bash` and the `perf` executable.

## Integration Points

It pairs with `flamegraph-report`, which later runs the Python flamegraph script on the recorded `perf.data`.

## Risks

Call-graph quality depends on unwind configuration, frame pointers, DWARF data, or LBR support. Additional user arguments can override or conflict with defaults.

## Test/Build Signals

Run the wrapper around a workload and verify a `perf.data` file with call-chain samples is produced.
