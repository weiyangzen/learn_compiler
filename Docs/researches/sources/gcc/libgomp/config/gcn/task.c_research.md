# Research: sources/gcc/libgomp/config/gcn/task.c

## Purpose
This file adapts generic task support to AMD GCN by declaring that host-style target task execution should never run on the accelerator and then including the shared task implementation.

## Important APIs/Data Structures
The local target hook is `gomp_target_task_fn(void *data)`, followed by inclusion of `../../task.c`.

## Control Flow
`gomp_target_task_fn` is `__builtin_unreachable()`, documenting that accelerator-only GCN code should not execute host-target task trampolines. All other task behavior comes from the included generic task source.

## Dependencies
It depends on `libgomp.h` and the generic `task.c` implementation.

## Integration Points
This is the target adaptation layer that lets GCN reuse generic task logic while explicitly ruling out an unsupported target-task callback path.

## Risks
If a code path unexpectedly invokes `gomp_target_task_fn` on GCN, the result is immediate undefined/unreachable behavior. That makes this file a strong assertion about scheduler topology.

## Test/Build Signals
Signals include successful compilation of generic task support on GCN and absence of runtime attempts to enter the unreachable target-task hook.
