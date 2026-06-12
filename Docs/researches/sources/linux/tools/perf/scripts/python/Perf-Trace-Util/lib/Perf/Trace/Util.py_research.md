# Research: sources/linux/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/Util.py

## Purpose

`Util.py` provides miscellaneous Python utilities for perf script handlers, including time conversion, basic statistics, terminal clearing, syscall-name lookup, and errno formatting.

## Important APIs/Data Structures

Constants describe futex commands and `NSECS_PER_SEC`. Helpers include `avg`, `nsecs`, `nsecs_secs`, `nsecs_nsecs`, `nsecs_str`, `add_stats`, `clear_term`, `syscall_name`, and `strerror`. Optional audit integration initializes `machine_to_id` and `machine_id`.

## Control Flow

At import time the module attempts to import `audit` and map the host machine to an audit architecture ID. If unavailable, it prints an installation warning once. Runtime helpers then format time, update stats tuples, clear the screen, translate syscall numbers, or translate errno values.

## Dependencies

It uses Python `errno` and `os`, and optionally the `audit` package.

## Integration Points

Python perf scripts can import these utilities for syscall-heavy reports and top-like terminal displays.

## Risks

`nsecs_str()` returns a one-element tuple because of a trailing comma. `add_stats()` computes a rolling average by halving prior average and new value, not a true arithmetic mean. Audit support is platform/package dependent.

## Test/Build Signals

Import the module with and without `python-audit`; verify syscall-name fallback and utility function outputs. Scripts using syscall decoding should show names when audit is available.
