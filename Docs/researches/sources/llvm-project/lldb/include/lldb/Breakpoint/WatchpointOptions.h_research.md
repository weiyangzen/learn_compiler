# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/WatchpointOptions.h

## Purpose
Declares the callback and thread-filter option bundle for watchpoints.

## Important APIs/Data Structures
`WatchpointOptions` stores a `WatchpointHitCallback`, baton shared pointer, synchronous-callback flag, and optional `ThreadSpec`. It provides constructors, copy helpers, assignment, callback setup/clearing/invocation, baton access, thread-spec access, descriptions, callback-only descriptions, `HasCallback`, `NullCallback`, and command callback data/baton types.

## Control Flow
When a watchpoint hit is processed, `Watchpoint` delegates callback timing and invocation to this option object. Thread-specific filters are stored here and consulted as part of stop decisions.

## Dependencies
Depends on `Baton`, `StringList`, LLDB private callback types, `ThreadSpec`, `Stream`, and `StoppointCallbackContext`.

## Integration Points
Embedded in `Watchpoint` and used by watchpoint command/script callback machinery. Its callback conventions mirror `BreakpointOptions`.

## Risks
Synchronous callbacks have the same restrictions as breakpoint callbacks and must not resume the target. Copying without callbacks is explicitly supported, so callers must choose copy semantics intentionally.

## Test/Build Signals
Watchpoint callback tests, synchronous callback tests, thread-specific watchpoint tests, and description output tests cover this header.
