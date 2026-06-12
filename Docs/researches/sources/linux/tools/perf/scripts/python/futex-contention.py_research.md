# Research: sources/linux/tools/perf/scripts/python/futex-contention.py

## Purpose

`futex-contention.py` measures futex wait contention from perf syscall trace events. It tracks how long each thread spends blocked in `FUTEX_WAIT` for a futex address and prints aggregate contention statistics at trace end.

## Important APIs and Data Structures

The script imports perf utility helpers from `PERF_EXEC_PATH`, particularly futex constants, `nsecs()`, and `add_stats()` from `Util`.

Global dictionaries hold transient and aggregate state:

- `process_names[tid]` maps thread IDs to command names.
- `thread_thislock[tid]` records the futex address currently waited on by a thread.
- `thread_blocktime[tid]` records the wait start time in nanoseconds.
- `lock_waits[(tid, lock)]` stores aggregate statistics returned by `add_stats()`, interpreted as minimum, maximum, average, and count.

Perf callbacks are `syscalls__sys_enter_futex`, `syscalls__sys_exit_futex`, `trace_begin`, and `trace_end`.

## Control Flow

On futex entry, the script masks `op` with `FUTEX_CMD_MASK` and ignores operations other than `FUTEX_WAIT`. For wait operations, it stores the command name, futex address, and start timestamp for the thread.

On futex exit, if the thread has a stored wait start, it computes elapsed nanoseconds from the exit timestamp, updates aggregate stats for `(tid, lock)`, and clears the transient per-thread state. At trace end, it prints one summary line per `(tid, lock)` pair with count, average, maximum, and minimum wait time.

## Dependencies

The script depends on perf's Python syscall tracepoint callback naming and argument signatures. It requires `PERF_EXEC_PATH` and `Util` definitions for `FUTEX_CMD_MASK`, `FUTEX_WAIT`, `nsecs()`, and `add_stats()`. Standard dependencies are `os` and `sys`.

It assumes syscall entry and exit events are both present and ordered sufficiently for a per-thread entry record to be matched with a later exit.

## Integration Points

The integration point is perf script processing of `syscalls:sys_enter_futex` and `syscalls:sys_exit_futex`. It is meant to be used with a perf recording that includes futex syscall events. The output is a plain-text terminal report and is not consumed by the SQL exporters or viewer.

## Risks

Nested or overlapping futex waits for the same TID would overwrite transient state, though normal syscall execution is one-at-a-time per thread. If an entry event is missing, the exit is ignored; if an exit event is missing, transient state remains until process end and is not reported. `process_names[tid]` can become stale if thread names change after the wait entry.

The code declares `process_names` twice, harmlessly replacing the first empty dict. Output iteration is unsorted, so report order follows dictionary iteration. It only measures `FUTEX_WAIT` originators and deliberately ignores wake operations.

## Test and Build Signals

A useful test records a workload with contended pthread mutexes or direct futex waits and includes futex syscall entry/exit tracepoints. Expected output should show one or more `lock <addr> contended` lines with nonzero counts and plausible nanosecond timings.

Static validation mainly checks that the perf utility import path resolves. Behavioral validation requires actual or synthetic perf callback invocation with paired enter/exit records.
