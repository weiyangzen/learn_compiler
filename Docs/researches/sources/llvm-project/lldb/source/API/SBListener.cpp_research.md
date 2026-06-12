# Research: sources/llvm-project/lldb/source/API/SBListener.cpp

## Purpose
`SBListener.cpp` implements the public event listener wrapper. It lets API clients subscribe to broadcasters or broadcaster classes, wait for events, peek or consume events, and inject/handle events.

## Important APIs/data structures
`SBListener` stores a `ListenerSP` in `m_opaque_sp`. Key methods include constructors, `AddEvent`, `Clear`, `StartListeningForEventClass`, `StopListeningForEventClass`, `StartListeningForEvents`, `StopListeningForEvents`, blocking wait variants, nonblocking peek/get variants, `HandleBroadcastEvent`, `GetSP`, `operator->`, `get`, and `reset`.

## Control flow
Subscription by class builds a `BroadcastEventSpec` and uses a debugger's broadcaster manager. Direct broadcaster subscription delegates to `Listener`. Wait calls translate timeout seconds into `Timeout<std::micro>`, where `UINT32_MAX` means no timeout; successful calls reset the passed `SBEvent` to the received event and failed calls reset it to null. Nonblocking get uses a zero-second timeout.

## Dependencies
Dependencies include `Listener`, `Broadcaster`, `Debugger`, `SBEvent`, `SBBroadcaster`, `SBDebugger`, `SBStream`, instrumentation, and timeout utilities.

## Integration points
This is a central API for process, target, breakpoint, and structured-data event delivery. `SBLaunchInfo` also stores listeners for launch operations.

## Risks
Default-constructed listeners are invalid until initialized with a name or `ListenerSP`; `AddEvent` does not check `m_opaque_sp` before dereferencing, so calling it on an invalid listener with a valid event risks a null dereference. `WaitForEvent` asserts on zero timeout in this legacy seconds-based overload.

## Test/build signals
Tests should cover class subscription, broadcaster subscription, wait/peek/get semantics, failed waits clearing output events, infinite timeout behavior, and invalid listener handling. Build signals include `Listener` timeout API or broadcaster manager changes.
