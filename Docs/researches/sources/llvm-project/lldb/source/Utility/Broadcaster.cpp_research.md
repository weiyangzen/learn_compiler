# Research: sources/llvm-project/lldb/source/Utility/Broadcaster.cpp

## Purpose
`Broadcaster.cpp` implements LLDB's event publication side. A `Broadcaster` owns a `BroadcasterImpl` that tracks listeners, event masks, optional primary listener routing, temporary hijacking listeners, and manager-mediated listener signup.

## Important APIs/data structures
Important types are `Broadcaster`, `Broadcaster::BroadcasterImpl`, `BroadcastEventSpec`, and `BroadcasterManager`. `BroadcasterImpl` stores weak normal listeners with masks, a primary listener, hijacking listener/mask stacks, event names, and a mutex. Key APIs include `AddListener`, `RemoveListener`, `BroadcastEvent`, `BroadcastEventIfUnique`, `EventTypeHasListeners`, `SetPrimaryListener`, `HijackBroadcaster`, `RestoreBroadcaster`, and `GetEventNames`. `BroadcasterManager` stores event specs and listener registrations.

## Control flow
Listeners are added under `m_listeners_mutex`, with dead weak pointers pruned during scans. Broadcasting stamps the event with the broadcaster, checks the top hijacker for matching event bits, logs the event, and routes either to the hijacker/primary listener or to all matching listeners. Unique broadcasts skip listeners that already have a pending matching event. Manager signup records class/mask subscriptions and later calls `StartListeningForEvents` on matching broadcasters.

## Dependencies
The file depends on `Broadcaster.h`, `Event.h`, `Listener.h`, `LLDBLog.h`, `Log.h`, `Stream.h`, and `StreamString.h`, plus standard mutex/vector/memory utilities.

## Integration points
Broadcasters connect asynchronous subsystems such as processes, targets, commands, and plugins to `Listener` event loops. `BroadcastEventSpec` and `BroadcasterManager` support registering for classes of broadcasters before a specific broadcaster exists.

## Risks
Routing semantics are subtle: hijackers get sole access for selected masks, primary listeners receive pending-listener bookkeeping, and unique checks can be racy by design if repeated. Lock ordering with `Listener` callbacks must remain stable to avoid deadlocks. Event masks are bitsets; overlapping registrations can accidentally steal or duplicate event bits.

## Test/build signals
`Broadcaster.cpp` is in `lldbUtility`. Useful tests include listener add/remove, primary listener behavior, hijack/restore nesting, unique event delivery, manager signup/destruction, and concurrent event publication.
