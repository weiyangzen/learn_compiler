# Research: sources/llvm-project/lldb/source/API/SBBroadcaster.cpp

## Purpose
`SBBroadcaster.cpp` implements the public wrapper around LLDB event broadcasters. It lets API clients broadcast events, add/remove listeners, inspect broadcaster names, and compare broadcaster handles.

## Important APIs/Data Structures
The class stores `Broadcaster *m_opaque_ptr` and an ownership flag. Constructors either create an `SBBroadcaster` with a name, wrap an existing broadcaster, or copy a non-owning reference. APIs include `BroadcastEventByType`, `BroadcastEvent`, `AddInitialEventsToListener`, `AddListener`, `RemoveListener`, `EventTypeHasListeners`, `GetName`, `Clear`, `reset`, and comparison operators.

## Control Flow
Methods check `m_opaque_ptr`, then delegate to private broadcaster methods. `reset` deletes the current broadcaster only when this wrapper owns it, then stores the new pointer and ownership flag.

## Dependencies
Dependencies include `SBEvent`, `SBListener`, private `Broadcaster`, private `Listener`, and instrumentation.

## Integration Points
SB broadcasters are returned by debugger, command interpreter, communication, and process-related APIs. They are key to event subscription and event fan-out in LLDB's public API.

## Risks
Manual ownership around a raw pointer is the main risk. Copying forces non-owning semantics, so lifetime must be managed by the origin object. Listener masks must match event-type constants from the source broadcaster.

## Test/Build Signals
Tests should cover owned and non-owned broadcasters, listener registration/removal, unique event broadcasting, initial events, comparison ordering, and clearing without double deletion.
