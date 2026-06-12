# Research: sources/linux/tools/perf/scripts/python/sctop.py

## Purpose
This script periodically displays top syscall counts, optionally filtered by process command name.

## Important APIs and Data Structures
`syscalls` is an `autodict` keyed by syscall id. `for_comm` and `interval` are parsed from positional arguments. The relevant callbacks are `trace_begin`, `raw_syscalls__sys_enter`, `syscalls__sys_enter`, and `print_syscall_totals`.

## Control Flow
At import time the script parses arguments. `trace_begin` starts a background thread running `print_syscall_totals`. Syscall-enter callbacks increment counters unless filtered out. The printer clears the terminal, prints sorted counts, clears the dictionary, sleeps, and repeats.

## Dependencies
It depends on perf Python trace utilities, `autodict`, `clear_term`, and `syscall_name`. It uses either Python 2 `thread` or Python 3 `_thread`.

## Integration Points
Perf invokes either raw or formatted syscall enter callbacks, both funneled through `raw_syscalls__sys_enter`. The script is meant for live or long-running perf script sessions.

## Risks
The background thread reads and clears `syscalls` without locking while callbacks update it. There is no `trace_end` shutdown path. Unknown syscall ids may be skipped through caught `TypeError`.

## Test and Build Signals
No standalone test exists. Runtime validation is a periodically refreshed table from `perf script -s sctop.py [comm] [interval]`.
