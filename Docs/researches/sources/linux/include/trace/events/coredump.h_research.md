# Research: sources/linux/include/trace/events/coredump.h

## Purpose
This header defines the `coredump` trace system event fired when a coredump attempt begins. It provides a stable monitoring hook for processes that generate core dumps.

## Important APIs/Data Structures
The single tracepoint is `coredump`. It accepts the triggering signal number and records that signal plus the current task command name in a fixed `TASK_COMM_LEN` array.

## Control Flow
Coredump code calls the event at the beginning of a dump attempt. `TP_fast_assign` stores `sig` and copies `current->comm`; `TP_printk` emits both fields.

## Dependencies
It includes `linux/sched.h` for `current`, `TASK_COMM_LEN`, and task command state, plus `linux/tracepoint.h`.

## Integration Points
The generated `coredump:coredump` event gives tracing, perf, or BPF consumers a lightweight signal that a process started coredump handling.

## Risks
It records only command name, not pid or executable path as explicit fields; consumers need trace metadata for task identity. The event marks coredump attempts, not necessarily successful core file creation.

## Test/Build Signals
Signals include generated event format with `sig` and `comm`, successful scheduler header integration, and runtime traces when a process faults or otherwise triggers a coredump path.
