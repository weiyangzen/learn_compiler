# Research: sources/llvm-project/libc/src/__support/threads/thread.h

## Purpose
Declares libc's internal thread abstraction, common thread attributes, return-value unions, TSS APIs, and platform hooks.

## Important APIs/Data Structures
Important types include `ThreadRunner`, `ThreadReturnValue`, `DetachState`, `ThreadStyle`, `DetachType`, `ThreadAttributes`, and `Thread`. `Thread` exposes runner overloads, join overloads, platform `run`, `join`, `detach`, `wait`, equality, `set_name`, `get_name`, and thread-local `self`.

## Control Flow
Inline overloads adapt POSIX and C runner signatures into a common `ThreadRunner`, call the platform `run`, and convert joined return values back to pointer or int forms. Platform implementations provide lifecycle behavior.

## Dependencies
Depends on atomics, optional, string view/stream, architecture property macros, and currently an unguarded Linux `EXEC_PAGESIZE` include.

## Integration Points
Used by platform thread implementations, identifier caching, C11 threads, pthread wrappers, and thread-local destructor management.

## Risks
The unguarded Linux header dependency is noted by TODO and can affect non-Linux portability. `ThreadAttributes` layout and stack alignment assumptions are shared with platform implementations.

## Test/Build Signals
Builds should cover all supported architectures for `STACK_ALIGNMENT`. Runtime tests should validate POSIX and C thread entry/return paths, detach states, joins, wait, and name APIs through platform implementations.
