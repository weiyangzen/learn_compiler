# Research: sources/llvm-project/lldb/include/lldb/API/SBBroadcaster.h

## Purpose
`SBBroadcaster` is the public wrapper for LLDB event broadcasters. It lets API clients broadcast events and manage listener subscriptions.

## Important APIs and Data Structures
The class supports construction by name, copy/assignment, validity, `Clear`, `BroadcastEventByType`, `BroadcastEvent`, `AddInitialEventsToListener`, `AddListener`, `RemoveListener`, `GetName`, `EventTypeHasListeners`, and comparison operators. It wraps a private `Broadcaster *` plus an ownership flag.

## Control Flow
Clients or LLDB subsystems create broadcasters, listeners subscribe to event masks, and events are broadcast by type or as `SBEvent` objects. Listener removal updates event-mask subscriptions.

## Dependencies
The header includes `SBDefines.h` and references `SBEvent` and `SBListener`. It friends command interpreter, communication, debugger, event, listener, process, and target wrappers.

## Integration Points
This is part of LLDB's public event system, used by debuggers, targets, processes, communications, and command interpreters.

## Risks
Ownership is explicit and must match the private broadcaster lifetime. Unique-event broadcasting semantics can affect event coalescing. Event masks must be consistent between broadcaster and listener.

## Test/Build Signals
Tests should create broadcasters, add/remove listeners, broadcast events, compare wrappers, and verify listener receipt. Header compile and event API binding tests are build signals.
