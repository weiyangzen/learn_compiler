# Research: sources/linux/tools/include/linux/sched/task.h

## Purpose

`sched/task.h` is an empty compatibility header for tools sources that include kernel task scheduler declarations but do not use them in the tools build.

## Important APIs/Data Structures

The file defines no task structures or APIs. Its only content is an include guard `_TOOLS_PERF_LINUX_SCHED_TASK_H`.

## Control Flow

There is no control flow; including it is a preprocessing no-op.

## Dependencies

The header has no dependencies.

## Integration Points

It integrates copied Linux code with the tools include tree by satisfying include paths. It is a placeholder rather than an implementation of task scheduling concepts.

## Risks

Consumers that require `task_struct` helpers or scheduler task APIs cannot use this header alone. Because the header is empty, missing API needs appear as compile errors in the including source.

## Test/Build Signals

The signal is successful compilation of sources whose task include is incidental. Any new direct task API use should fail fast and drive either a real shim or a source cleanup.
