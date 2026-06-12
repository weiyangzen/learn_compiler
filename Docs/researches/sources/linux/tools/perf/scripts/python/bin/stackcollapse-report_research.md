# Research: sources/linux/tools/perf/scripts/python/bin/stackcollapse-report

## Purpose

`stackcollapse-report` runs the Python stack-collapse report over recorded perf data.

## Important APIs/Data Structures

It invokes `perf script -s "$PERF_EXEC_PATH"/scripts/python/stackcollapse.py "$@"`.

## Control Flow

All user arguments are passed through to `perf script`, which loads `stackcollapse.py`.

## Dependencies

It depends on `/bin/sh`, `perf`, `PERF_EXEC_PATH`, and `scripts/python/stackcollapse.py`.

## Integration Points

It is the report half of the stackcollapse wrapper pair and emits short collapsed callgraph form for scripting or flame graph pipelines.

## Risks

Useful output depends on recorded call-chain data. `PERF_EXEC_PATH` must be set correctly.

## Test/Build Signals

Run after a compatible `perf record`; expected output is collapsed stack lines.
