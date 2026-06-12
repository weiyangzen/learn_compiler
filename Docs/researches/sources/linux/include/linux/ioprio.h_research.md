# Research: sources/linux/include/linux/ioprio.h

## Purpose
This header defines kernel helpers for I/O priority encoding, validation, inheritance from CPU scheduler policy, and task I/O priority retrieval. It bridges `io_context` state with the UAPI I/O priority classes.

## Important APIs/Data Structures
`IOPRIO_DEFAULT` encodes `IOPRIO_CLASS_NONE` with data 0. `ioprio_valid()` validates that a priority class is between none and idle. `task_nice_ioprio()` maps task nice values to best-effort I/O priority data. `task_nice_ioclass()` maps idle policy to idle class, RT/deadline policy to RT class, and other tasks to best-effort. `__get_task_ioprio()`, `get_current_ioprio()`, `set_task_ioprio()`, and `ioprio_check_cap()` are the main helpers.

## Control Flow
When block support is enabled, `__get_task_ioprio()` reads the task's `io_context`. If no context exists, or if the stored class is `IOPRIO_CLASS_NONE`, it derives priority from scheduler policy and nice value. For non-current tasks, it asserts that `alloc_lock` is held. Without block support, priority retrieval returns `IOPRIO_DEFAULT` and capability checks return `-ENOTBLK`.

## Dependencies
The header includes scheduler policy helpers, RT/deadline helpers, `iocontext.h`, and UAPI `linux/ioprio.h`. Real task priority lookup depends on `CONFIG_BLOCK`.

## Integration Points
Block layer scheduling, system calls that set I/O priority, and code querying current task priority use this header. It directly consumes `task_struct->io_context` and the `io_context->ioprio` field.

## Risks
Callers querying another task must hold the correct lock to keep `io_context` stable. Derived priorities can differ from explicitly set priorities, so code must distinguish class none from a valid class. Disabled block builds report unsupported capability checks.

## Test/Build Signals
Build with and without `CONFIG_BLOCK`. Runtime tests should cover explicit priority, default derived priority for nice values, SCHED_IDLE mapping, RT/deadline mapping, permission checks in `ioprio_check_cap()`, and non-current task locking assertions in debug builds.
