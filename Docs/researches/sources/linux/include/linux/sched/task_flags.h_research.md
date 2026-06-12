# Research: sources/linux/include/linux/sched/task_flags.h

## Purpose
Compatibility forwarding header for task flag definitions exposed by `linux/sched.h`.

## Important APIs/Data Structures
No local declarations. Including it imports PF flags such as `PF_EXITING`, `PF_KTHREAD`, memalloc PF flags, and PFA helpers from `linux/sched.h`.

## Control Flow
Only preprocessor inclusion occurs.

## Dependencies
Depends entirely on `linux/sched.h`.

## Integration Points
Keeps old include sites building when they ask for scheduler task flags through the sched subdirectory.

## Risks
This is a broad include shim, so it can hide dependency bloat and does not provide an isolated task-flags-only API.

## Test/Build Signals
Build signal is successful compilation of legacy task flag users.
