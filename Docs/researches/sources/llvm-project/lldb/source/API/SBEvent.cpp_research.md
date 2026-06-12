# Research: sources/llvm-project/lldb/source/API/SBEvent.cpp

## Purpose
`SBEvent.cpp` implements the public event wrapper used by listeners and broadcasters. It exposes event type, flavor, broadcaster identity, string payloads, reset/clear operations, and descriptions.

## Important APIs/Data Structures
The class wraps an `EventSP m_event_sp` and may also hold a raw `Event *m_opaque_ptr` for borrowed events. APIs include constructors from type/string, `EventSP`, or raw event, `GetDataFlavor`, `GetType`, `GetBroadcaster`, `GetBroadcasterClass`, broadcaster matching, `Clear`, `reset`, `IsValid`, `GetCStringFromEvent`, and `GetDescription`.

## Control Flow
Accessors choose the current event pointer from owned or raw state, then delegate to private `Event`. Clearing resets both ownership forms. Broadcaster APIs wrap private broadcaster pointers in `SBBroadcaster` without taking ownership.

## Dependencies
Dependencies include private `Event`, `EventDataBytes`, `Broadcaster`, public `SBBroadcaster`, `SBStream`, and instrumentation.

## Integration Points
`SBEvent` is the transport object for `SBListener`, breakpoint events, process events, debugger progress/diagnostics, command interpreter events, and communication events.

## Risks
Borrowed raw events require external lifetime guarantees. Event payload interpretation is type/flavor-specific and done by other APIs. Broadcaster pointer comparisons can fail after broadcaster destruction.

## Test/Build Signals
Tests should cover owned and borrowed events, string payload events, type/flavor reporting, broadcaster matching, clear/reset, descriptions, and event-specific decoders such as breakpoint and debugger progress helpers.
