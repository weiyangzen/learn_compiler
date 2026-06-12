# Research: sources/linux/tools/perf/scripts/python/syscall-counts-by-pid.py

## Purpose
This script summarizes syscall-enter counts grouped by command name, PID, and syscall, optionally filtered by a command name or PID argument.

## Important APIs and Data Structures
`syscalls` is a nested `autodict` addressed as `syscalls[comm][pid][id]`. `for_comm` and `for_pid` are parsed from a single optional argument. The main callbacks are `trace_begin`, `trace_end`, `raw_syscalls__sys_enter`, and `syscalls__sys_enter`.

## Control Flow
At import time, the script validates arguments and chooses a filter. `trace_begin` prints a stop prompt. Syscall callbacks apply the filter and increment nested counters. `trace_end` calls `print_syscall_totals`, which prints each comm/PID group and sorted syscall counts.

## Dependencies
It imports perf trace utilities through `PERF_EXEC_PATH`, `autodict` from `Core`, and `syscall_name` from `Util`.

## Integration Points
Perf may deliver either raw syscall or formatted syscall callbacks; the formatted callback delegates to the raw implementation with `locals()`.

## Risks
The filter treats argument strings parseable as integers as PIDs, not command names. Unknown syscall ids may cause `syscall_name` issues depending on utility behavior. Long-running traces retain all counts until trace end.

## Test and Build Signals
No direct test exists. Validation is a grouped final table after stopping `perf script -s syscall-counts-by-pid.py [comm|pid]`.
