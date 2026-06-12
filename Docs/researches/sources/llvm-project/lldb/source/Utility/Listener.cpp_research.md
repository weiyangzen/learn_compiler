# Research: sources/llvm-project/lldb/source/Utility/Listener.cpp

## Purpose
`Listener.cpp` implements LLDB's event consumption side. A `Listener` subscribes to broadcasters, owns an event queue, waits for matching events, handles pending-listener bookkeeping, and can register for future broadcasters via `BroadcasterManager`.

## Important APIs/data structures
The main type is `Listener`, with name, broadcaster subscription containers, manager subscriptions, event queue, and synchronization primitives declared in the header. Key APIs include `Clear`, `StartListeningForEvents`, `StopListeningForEvents`, `BroadcasterWillDestruct`, `BroadcasterManagerWillDestruct`, `AddEvent`, `FindNextEventInternal`, peek/get event variants, `HandleBroadcastEvent`, `StartListeningForEventSpec`, `StopListeningForEventSpec`, and `MakeListener`.

## Control flow
Subscription APIs coordinate with `Broadcaster::AddListener`/`RemoveListener` and remember granted event masks. `AddEvent` pushes into the listener queue and signals waiters. Internal find/get logic scans queued events by broadcaster and event type, optionally removes the match, and calls event removal hooks. Manager event-spec APIs register interest in broadcaster classes and are cleaned up when managers destruct.

## Dependencies
The file depends on `Listener.h`, `Broadcaster.h`, `Event.h`, `LLDBLog.h`, and standard algorithm/memory utilities.

## Integration points
Listeners are used by command loops, process control, tests, and asynchronous API consumers to wait for events emitted by `Broadcaster`. They are tightly coupled with `Event` pending-listener behavior and `BroadcasterManager` lifecycle callbacks.

## Risks
Event queue locking and condition-variable behavior are concurrency-sensitive. Removing events must correctly notify pending listeners or events can be considered alive too long. Manager and broadcaster destruction callbacks must avoid stale subscriptions.

## Test/build signals
`Listener.cpp` builds into `lldbUtility`. Tests should cover timeouts, peek versus get, broadcaster/type filtering, concurrent add/wait, subscription masks, manager destruction, and pending-listener removal.
