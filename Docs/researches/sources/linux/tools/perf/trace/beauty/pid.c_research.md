# Research: sources/linux/tools/perf/trace/beauty/pid.c

## Purpose
Formats pid syscall arguments with perf's thread-awareness rather than printing only raw numbers.

## Important APIs/Data Structures
Uses `syscall_arg__scnprintf_pid`, `thread__comm_str`, and standard long formatting fallback behavior.

## Control Flow
The formatter looks up the pid in perf trace thread state and appends or substitutes process identity information when available; otherwise it keeps numeric pid output.

## Dependencies
Depends on perf thread tracking in `struct trace`/`struct thread` and syscall argument helpers.

## Integration Points
Used by perf trace for syscall pid arguments where process context improves readability.

## Risks
Thread state can be incomplete for short-lived or unseen pids, so output may vary between annotated and raw numeric forms.

## Test/Build Signals
Runtime signal is pid arguments annotated with known command/thread names during `perf trace`.
