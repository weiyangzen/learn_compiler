# Research: sources/linux/include/linux/pid.h

## Purpose
`pid.h` defines the kernel's internal PID object model and helper APIs for referring to tasks, thread groups, process groups, and sessions safely across PID reuse and PID namespaces.

## Important APIs/Data Structures
- `struct upid` stores a numeric PID and the namespace in which it is visible.
- `struct pid` is the refcounted PID object, with namespace level, task lists for each `enum pid_type`, pidfs metadata, inode list, pidfd wait queue, RCU head, and flexible `numbers[]` namespace mappings.
- PIDFD helpers include `pidfd_pid()`, `pidfd_get_pid()`, `pidfd_get_task()`, `pidfd_prepare()`, and `do_notify_pidfd()`.
- Reference and lookup helpers include `get_pid()`, `put_pid()`, `pid_task()`, `get_pid_task()`, `get_task_pid()`, `find_pid_ns()`, `find_vpid()`, `find_get_pid()`, `find_ge_pid()`, `alloc_pid()`, `free_pid()`, and `disable_pid_allocation()`.
- Attachment helpers include `attach_pid()`, `detach_pid()`, `change_pid()`, `exchange_tids()`, and `transfer_pid()`.
- Namespace-number helpers include `pid_nr()`, `pid_nr_ns()`, `pid_vnr()`, `task_pid_nr*()`, `task_tgid_nr*()`, `task_pgrp_nr*()`, `task_session_nr*()`, and parent PID helpers.

## Control Flow
PID allocation creates a `struct pid` with one numeric ID per visible namespace level. Tasks attach to PID objects under tasklist locking; lookups happen under tasklist lock or RCU. Callers hold `struct pid` references instead of raw `pid_t` values to avoid PID reuse races, then translate to namespace-relative numbers as needed.

## Dependencies
The header depends on PID type definitions, RCU lists, refcounting, rhashtable types, scheduler/task definitions, and wait queues. It also integrates with pid namespaces and pidfs.

## Integration Points
It underpins process management, signal delivery, procfs/pidfs, pidfds, namespaces, task lookup, session and process group management, and scheduler-visible task identifiers.

## Risks
Locking and lifetime rules are critical. Raw `pid_t` values can become stale after PID reuse, while `struct task_struct` references can be heavy or stale after exit. PID task iteration macros require RCU/tasklist protection. `pid_alive()` must be checked before dereferencing parent/task PID fields that may be invalid during exit.

## Test/Build Signals
Build signals include process, namespace, pidfd, procfs, and pidfs code. Runtime signals include fork/exit stress, PID namespace nesting, pidfd wait/notification tests, process group/session behavior, and RCU/tasklist lock debugging.
