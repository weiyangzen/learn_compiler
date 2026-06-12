# Research: sources/linux/tools/perf/scripts/python/compaction-times.py

## Purpose

`compaction-times.py` reports time and work counters for Linux memory compaction trace events.

## Important APIs/Data Structures

Option classes `popt` and `topt` define display modes. Filters are `comm_filter` and `pid_filter`. `pair` stores paired counters, `cnode` stores one compaction instance, and `chead` manages pending and completed compactions per PID plus global totals.

## Control Flow

Import-time option parsing configures filters and display mode. `compaction__mm_compaction_begin()` creates a pending node. Migration and isolation handlers increment pending counters. `compaction__mm_compaction_end()` completes timing and aggregates results. `trace_end()` prints total and optional per-process or per-instance output.

## Dependencies

It uses Python `os`, `sys`, `re`, and `signal`, and expects perf script to call named compaction tracepoint handlers.

## Integration Points

Run through `perf script report compaction-times.py -- ...` on data containing `compaction:mm_compaction_*` tracepoints. It is intended to analyze forced or natural memory compaction stalls.

## Risks

Missing begin/end events produce stderr warnings or lost data. Pending state is keyed only by PID, so overlapping compactions in the same PID would conflict. Option parsing is manual and sensitive to argument order.

## Test/Build Signals

Force compaction with `/proc/sys/vm/compact_memory`, record compaction tracepoints, and run the script. Expected output starts with `total:` and optional per-PID details.
