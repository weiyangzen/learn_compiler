# Research: sources/linux/tools/perf/scripts/python/bin/task-analyzer-record

## Purpose

`task-analyzer-record` records scheduler events needed by the task analyzer script.

## Important APIs/Data Structures

It invokes `perf record -e sched:sched_switch -e sched:sched_migrate_task "$@"`.

## Control Flow

All user arguments are forwarded to `perf record` while forcing scheduler switch and migrate events.

## Dependencies

It depends on `/bin/bash`, `perf`, and the two scheduler tracepoints.

## Integration Points

It pairs with `task-analyzer-report`, which runs `task-analyzer.py` over the recorded trace.

## Risks

Tracepoint permissions are required. Long recordings can produce large perf.data files on busy systems.

## Test/Build Signals

Run under scheduler activity and verify perf data contains `sched_switch` and `sched_migrate_task` events.
