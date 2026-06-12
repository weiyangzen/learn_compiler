# Research: sources/linux/include/linux/sched/vhost_task.h

## Purpose
Declares the scheduler-facing vhost task abstraction for creating, starting, stopping, and waking dedicated vhost worker tasks.

## Important APIs/Data Structures
Forward-declares `struct vhost_task` and exports `vhost_task_create()`, `vhost_task_start()`, `vhost_task_stop()`, and `vhost_task_wake()`.

## Control Flow
A caller creates a vhost task with a boolean work function, kill handler, argument, and name; then starts it, wakes it for work, and stops it during teardown.

## Dependencies
Depends on bool type availability from prior includes in users and implementation support for vhost task scheduling.

## Integration Points
Used by vhost subsystems that need kernel-scheduled worker context with controlled lifecycle and wake semantics.

## Risks
The work callback and kill handler lifetimes must outlive the vhost task. Stop/wake ordering must prevent waking freed worker state.

## Test/Build Signals
Build signal is vhost task user compilation. Runtime signals include create/start/wake/stop lifecycle tests and teardown races under vhost workloads.
