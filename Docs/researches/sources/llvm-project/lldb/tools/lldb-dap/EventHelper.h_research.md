# Research: sources/llvm-project/lldb/tools/lldb-dap/EventHelper.h

## Purpose
Declares helper APIs for emitting DAP events from LLDB state and events.

## Important APIs/data structures
Defines `LaunchMethod` and functions such as `SendExtraCapabilities`, `SendProcessEvent`, `SendThreadStoppedEvent`, `SendStdOutStdErr`, `SendContinuedEvent`, `SendProcessExitedEvent`, `SendInvalidatedEvent`, `SendMemoryEvent`, and `EventThread`.

## Control flow
Most helpers take a `DAP &` and synchronously send one DAP event. `EventThread` is the long-running listener loop that dispatches LLDB events to the right session.

## Dependencies
Uses DAP forward declarations, protocol event types, LLDB constants/types, LLVM arrays, and LLVM errors.

## Integration points
Request handlers call helpers when configuration completes, restart occurs, or memory changes. The session manager creates `EventThread` for shared debugger event handling.

## Risks
Helpers assume valid DAP target/process state. Capability-gated events must remain aligned with client feature flags.

## Test/build signals
Compile-time checks validate protocol declarations. Runtime tests should assert emitted event bodies match DAP semantics for process, stopped, continued, invalidated, and memory events.
