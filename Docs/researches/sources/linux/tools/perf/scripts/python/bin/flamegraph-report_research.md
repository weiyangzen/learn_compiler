# Research: sources/linux/tools/perf/scripts/python/bin/flamegraph-report

## Purpose

`flamegraph-report` is a wrapper that converts recorded perf data into flame graph input/output through the Python flamegraph script.

## Important APIs/Data Structures

It invokes `perf script -s "$PERF_EXEC_PATH"/scripts/python/flamegraph.py "$@"`.

## Control Flow

All arguments are forwarded to `perf script`, which loads `flamegraph.py` as the script handler.

## Dependencies

It depends on `/bin/bash`, `perf`, `PERF_EXEC_PATH`, and `scripts/python/flamegraph.py`.

## Integration Points

It is the report side of the flamegraph record/report wrapper pair and consumes data produced by `flamegraph-record` or compatible `perf record` runs.

## Risks

`PERF_EXEC_PATH` must point to a perf installation with the Python script. Input data must include call chains for useful flame graphs.

## Test/Build Signals

Run after `flamegraph-record`; successful execution should emit flamegraph-formatted output from `flamegraph.py`.
