# Research: sources/linux/include/linux/sched/hotplug.h

## Purpose
Declares scheduler hooks for CPU hotplug bring-up, activation, deactivation, dying, and idle task exit handling.

## Important APIs/Data Structures
Exports `sched_cpu_starting()`, `sched_cpu_activate()`, `sched_cpu_deactivate()`, and under hotplug `sched_cpu_wait_empty()` and `sched_cpu_dying()`; otherwise the latter two are `NULL`. `idle_task_exit()` is an inline no-op in this header.

## Control Flow
CPU hotplug state machine calls scheduler hooks as a CPU starts, becomes active, is deactivated, drains runnable work, and dies. Non-hotplug builds omit wait-empty/dying callbacks.

## Dependencies
Depends on CPU hotplug configuration and scheduler implementation for runqueue migration/draining.

## Integration Points
Used by CPU hotplug core to coordinate runqueue state, task migration, and idle task lifecycle around CPU online/offline transitions.

## Risks
Hook ordering is critical: deactivation and wait-empty must happen before a CPU is removed from scheduling domains. Null callbacks in non-hotplug builds require callers to handle optional steps correctly.

## Test/Build Signals
Build with HOTPLUG_CPU on/off. Runtime signals include CPU online/offline stress, runqueue drain checks, and no runnable tasks left on dying CPUs.
