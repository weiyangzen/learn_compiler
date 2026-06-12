# Research: sources/llvm-project/lldb/source/Breakpoint/WatchpointOptions.cpp

## Purpose
This file implements user-configurable watchpoint options: hit callbacks, callback batons, synchronous/asynchronous callback selection, thread restrictions, and textual descriptions.

## Important APIs/Data Structures
`WatchpointOptions` stores a `WatchpointHitCallback`, `BatonSP`, callback synchronous flag, and optional `ThreadSpec`. It also defines `NullCallback` and `CommandBaton::GetDescription` for command-backed watchpoint actions.

## Control Flow
Construction installs `NullCallback`. Copy and assignment copy callback state and deep-copy `ThreadSpec` when present. `CopyOptionsNoCallback` temporarily clears callbacks to clone only non-callback options, then restores the original. `SetCallback`, `ClearCallback`, `InvokeCallback`, and `HasCallback` manage callback dispatch. Thread-spec accessors lazily allocate `ThreadSpec`. Description methods print thread restrictions and command callback text depending on description level.

## Dependencies
It depends on `StoppointCallbackContext`, `Process`, `Target`, `ThreadSpec`, `Stream`, `StringList`, `Baton`, and LLDB callback type definitions.

## Integration Points
`Watchpoint` delegates callback and option behavior here. Command objects that attach watchpoint commands store command source in a `CommandBaton`. Stop handling calls `InvokeCallback` with the current `StoppointCallbackContext`.

## Risks
`InvokeCallback` only calls the callback when context synchronous mode matches the option; mismatches silently return true. Assignment does not explicitly clear an existing thread spec when the right-hand side has none, so stale state should be considered when modifying this code. `CopyOptionsNoCallback` mutates and restores the original, so exception-free assumptions matter.

## Test/Build Signals
This file builds into `lldbBreakpoint`. Tests should cover null callbacks, synchronous versus asynchronous callback gating, baton lifetime, thread-spec copying, command descriptions, and callback-free option copying.
