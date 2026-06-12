# Research: sources/linux/tools/perf/scripts/python/failed-syscalls-by-pid.py

## Purpose

`failed-syscalls-by-pid.py` is a small perf Python trace script that counts failed system calls by command name, PID, syscall ID, and error return value. It optionally filters to one command name or one PID passed on the command line.

The output is a terminal summary printed at trace end, intended for quick system-wide failure analysis.

## Important APIs and Data Structures

The script imports perf's Python trace helpers from `PERF_EXEC_PATH`, including `perf_trace_context`, `Core`, and `Util`. It relies on `autodict()` for nested dictionaries, `syscall_name(id)` for syscall ID formatting, and `strerror(ret)` for error return formatting.

Global filters are `for_comm` and `for_pid`. The main accumulator is `syscalls`, used as `syscalls[comm][pid][id][ret] = count`.

Perf callbacks are:

- `trace_begin()` prints an interrupt hint.
- `trace_end()` calls `print_error_totals()`.
- `raw_syscalls__sys_exit(...)` receives syscall exit events with callchain context.
- `syscalls__sys_exit(...)` adapts the non-raw tracepoint signature by forwarding `locals()` to `raw_syscalls__sys_exit()`.

## Control Flow

Startup appends the perf trace utility library path, parses at most one argument, and treats it as an integer PID when possible or as a command name otherwise. During tracing, each syscall exit callback applies the selected filter. Negative return values are failures, so the nested count for that command, PID, syscall ID, and return code is incremented.

At trace end, the script prints a heading, then walks commands, PIDs, syscall IDs, and return values. Return values for each syscall are sorted by count and then return code in descending order.

## Dependencies

The script depends on the perf Python scripting environment, especially the raw or formatted syscall exit tracepoints and utility functions from perf's `Perf-Trace-Util` package. It requires `PERF_EXEC_PATH` in the environment. Standard dependencies are `os` and `sys`.

It assumes syscall exit tracepoint fields include `id` and `ret`, and that `ret < 0` denotes a failed syscall.

## Integration Points

The integration point is `perf script -s` with syscall exit events available in the perf data stream. The callback names map directly to perf event names: `raw_syscalls:sys_exit` and `syscalls:sys_exit`.

It can be used interactively with live recording or on existing perf data, and its output is plain text rather than a generated artifact consumed by another script.

## Risks

The `usage` string names `syscall-counts-by-pid.py`, which does not match this file name and can mislead users. A PID of `0` cannot be filtered correctly because the callback condition uses truthiness (`for_pid and ...`), so `0` behaves like no PID filter. Dictionary traversal order is not sorted for command, PID, or syscall keys, making output order dependent on runtime insertion order.

The script catches any exception while parsing the argument as an integer and treats it as a command name, so malformed numeric-looking input falls through silently. It only counts negative returns and does not decode success counts.

## Test and Build Signals

A smoke test is running perf with syscall exit tracing and a workload that produces failures, then invoking this script with no filter, a command filter, and a PID filter. Expected output includes per-command headings and `err = <name>` rows.

Static checks should confirm imports resolve under a perf runtime with `PERF_EXEC_PATH` set. Meaningful behavioral testing needs perf tracepoint data because the callback signatures are supplied by perf.
