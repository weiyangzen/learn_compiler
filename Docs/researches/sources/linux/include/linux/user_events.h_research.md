# Research: sources/linux/include/linux/user_events.h

## Purpose
Declares kernel hooks for the user_events tracing facility. It tracks per-mm user-event state and exposes fork, exec, and exit integration points for task lifecycle handling.

## Important APIs/Data Structures
The enabled path defines `user_event_mm` with a list, refcount, `mm_struct` pointer, page pointer, and delayed work. It declares duplication and removal helpers and inline lifecycle wrappers `user_events_fork`, `user_events_execve`, and `user_events_exit`. Disabled stubs are no-ops.

## Control Flow
On fork, the wrapper duplicates user-event mm state from the previous task into the new task. On exec and exit, it removes the task's association. Delayed work can clean or update resources tied to the mm.

## Dependencies
Includes list, refcount, mm types, workqueue, and `uapi/linux/user_events.h`. It depends on task lifecycle code calling the inline wrappers and the tracing/user_events implementation under the enabled config.

## Integration Points
Integrated by fork, exec, and exit paths and by the tracing subsystem that exposes user_events to userspace producers.

## Risks
Lifecycle ordering is important because mm state can outlive tasks and delayed work can race with exit. Refcounting and list handling must prevent use-after-free. Disabled stubs mean call sites should not require side effects when tracing support is absent.

## Test/Build Signals
Build signals are configs with and without user_events support. Runtime validation should exercise user-event registration across fork, exec, exit, mm teardown, delayed cleanup, and tracing output visibility.
