# Research: sources/llvm-project/lldb/unittests/Utility/ListenerTest.cpp

## Purpose
Tests `Listener` event retrieval APIs for immediate, timed, infinite-wait, broadcaster-filtered, type-filtered, and event-spec subscription scenarios.

## Important APIs/Data Structures
Uses `Listener`, `Broadcaster`, `BroadcasterManager`, `BroadcastEventSpec`, `EventSP`, `ListenerSP`, `StartListeningForEvents`, `GetEvent`, `GetEventForBroadcaster`, `GetEventForBroadcasterWithType`, `StartListeningForEventSpec`, and `StopListeningForEventSpec`.

## Control Flow
Immediate and short-wait tests assert empty queues return false, then broadcast events and retrieve them through different filters. Infinite waits use `std::async` to broadcast after a delay. Event-spec tests register for future broadcasters of a class, stop listening, and verify only the checked-in broadcaster from the active period delivers an event.

## Dependencies
Depends on broadcaster/event/listener headers, `<future>`, `<thread>`, and GTest.

## Integration Points
Listener is central to LLDB's asynchronous process, target, and broadcaster notifications.

## Risks
Timeout behavior and queue filtering are timing-sensitive. Event-spec registration with `BroadcasterManager` must avoid stale subscriptions after stop.

## Test/Build Signals
Part of `UtilityTests`; failures indicate listener queue, wait, or broadcaster-manager subscription regressions.
