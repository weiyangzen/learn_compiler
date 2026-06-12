# Research: sources/linux/tools/perf/scripts/python/bin/task-analyzer-report

## Purpose

`task-analyzer-report` runs the Python task analyzer over scheduler perf data.

## Important APIs/Data Structures

It invokes `perf script -s "$PERF_EXEC_PATH"/scripts/python/task-analyzer.py -- "$@"`.

## Control Flow

Arguments after the wrapper are passed to the Python script after `--`, preserving script-specific options.

## Dependencies

It depends on `/bin/bash`, `perf`, `PERF_EXEC_PATH`, and `scripts/python/task-analyzer.py`.

## Integration Points

It consumes data produced by `task-analyzer-record`, especially scheduler switch and migration tracepoints.

## Risks

Missing required scheduler events limits report usefulness. `PERF_EXEC_PATH` must resolve to the installed script.

## Test/Build Signals

Run after `task-analyzer-record`; expected output is task timing analysis from `task-analyzer.py`.
