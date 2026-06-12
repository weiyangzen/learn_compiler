# Research: sources/linux/include/linux/cn_proc.h

## Purpose
This header declares process-event connector notification hooks used to report task lifecycle and identity changes.

## Important APIs/Data Structures
When `CONFIG_PROC_EVENTS` is enabled it declares `proc_fork_connector()`, `proc_exec_connector()`, `proc_id_connector()`, `proc_sid_connector()`, `proc_ptrace_connector()`, `proc_comm_connector()`, `proc_coredump_connector()`, and `proc_exit_connector()`. Disabled builds provide inline no-op versions.

## Control Flow
Core process-management code calls the appropriate connector hook when a fork, exec, ID change, session change, ptrace event, command-name change, coredump, or exit occurs. The implementation sends connector events to interested listeners.

## Dependencies
It depends on `struct task_struct` and `CONFIG_PROC_EVENTS`.

## Integration Points
The header connects scheduler/process lifecycle code with the connector subsystem's process event stream.

## Risks
No-op stubs mean callers cannot infer that events were delivered. Hooks must be placed at points where task state is valid and event ordering is meaningful.

## Test/Build Signals
Build signals include clean compilation with and without `CONFIG_PROC_EVENTS`. Runtime signals include receipt of process connector events for each lifecycle path when enabled.
