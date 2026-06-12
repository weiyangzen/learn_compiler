# Research: sources/llvm-project/lldb/include/lldb/Breakpoint/Watchpoint.h

## Purpose
Declares LLDB's user-level watchpoint object. A watchpoint monitors a memory range for read/write/modify events, holds callback and condition behavior, and records old/new watched values.

## Important APIs/Data Structures
`Watchpoint` derives from `StoppointSite` and `enable_shared_from_this`. It includes nested `WatchpointEventData`, variable-watchpoint baton/context types, target reference, enabled/hardware/variable/ephemeral flags, read/write/modify bits, ignore count, declaration/spec strings, old/new value objects, compiler type, status, `WatchpointOptions`, and optional condition expression. APIs cover enabling, type bits, ignore counts, snapshots, variable disabler setup, descriptions, callbacks, conditions, ephemeral mode, and compiler type access.

## Control Flow
Targets create watchpoints for a memory range and process plugins enable hardware resources. On a hit, `ShouldStop` checks access type, ignore count, thread/options, conditions, and callbacks, and may capture/report watched values. Variable watchpoints can install a callback to disable the watchpoint when a local variable leaves scope.

## Dependencies
Depends on `StoppointSite`, `WatchpointOptions`, `CompilerType`, `Target`, `UserID`, `ValueObject`, `UserExpression`, status handling, and event infrastructure.

## Integration Points
Stored in `WatchpointList`, attached to `WatchpointResource` hardware register abstractions, and consumed by `StopInfoWatchpoint`. Events are broadcast through `WatchpointEventData`.

## Risks
Ephemeral mode must prevent recursive watchpoint hits without losing user-requested disabled state. Condition expression lifetime/evaluation and watched-value snapshots depend on valid execution contexts.

## Test/Build Signals
Watchpoint set/hit/delete tests, read/write/modify mode tests, ignore-count tests, condition/callback tests, variable-lifetime disabling tests, and snapshot output tests apply.
