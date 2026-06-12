# Research: sources/linux/include/linux/sched/xacct.h

## Purpose
Defines extended task I/O accounting helpers for read/write byte counters and syscall counters.

## Important APIs/Data Structures
Provides `add_rchar()`, `add_wchar()`, `inc_syscr()`, and `inc_syscw()`, which update `task_struct.ioac` fields when `CONFIG_TASK_XACCT` is enabled and no-op otherwise.

## Control Flow
Callers account bytes or syscall counts directly to the target task I/O accounting structure. Disabled configs preserve call sites with empty inline functions.

## Dependencies
Includes `linux/sched.h`; depends on `task_io_accounting` fields in `task_struct` and `CONFIG_TASK_XACCT`.

## Integration Points
Used by filesystem and syscall paths to maintain per-task extended accounting visible through taskstats/proc accounting paths.

## Risks
Counters are simple increments and may need external serialization or per-task context assumptions from callers. Disabled builds silently drop accounting.

## Test/Build Signals
Build with TASK_XACCT on/off. Runtime signals include read/write syscall accounting and taskstats/proc I/O counter validation.
