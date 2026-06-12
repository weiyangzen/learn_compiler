# Research: sources/linux/tools/perf/scripts/python/syscall-counts.py

## Purpose
This script summarizes system-wide syscall-enter counts, optionally filtered by command name.

## Important APIs and Data Structures
`syscalls` is an `autodict` keyed by syscall id. `for_comm` stores the optional command filter. `print_syscall_totals` sorts by count and syscall id and resolves ids with `syscall_name`.

## Control Flow
Arguments are parsed at import. `trace_begin` tells the user to stop collection. `raw_syscalls__sys_enter` filters and increments counters. `syscalls__sys_enter` delegates to the raw callback. `trace_end` prints the final table.

## Dependencies
The script depends on perf Python trace utilities from `PERF_EXEC_PATH`, `Core.autodict`, and `Util.syscall_name`.

## Integration Points
Perf script invokes raw or formatted syscall-enter callbacks for captured syscall events.

## Risks
Counts are retained until the end, so very long runs have unbounded logical duration but bounded syscall-id cardinality. Filtering is exact on `common_comm`. Missing syscall-name mappings affect readability.

## Test and Build Signals
No direct tests exist. Runtime signal is a final sorted syscall count table.
