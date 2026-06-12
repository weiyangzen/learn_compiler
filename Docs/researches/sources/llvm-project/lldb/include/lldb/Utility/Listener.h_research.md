# Research: sources/llvm-project/lldb/include/lldb/Utility/Listener.h

## Purpose
`Listener` owns event subscriptions and queued events for LLDB's broadcaster system. It lets clients subscribe to broadcasters or broadcaster managers, wait for matching events, peek without removal, and run optional callbacks.

## Important APIs/Data Structures
`Listener` derives from `std::enable_shared_from_this`. It defines `HandleBroadcastCallback`, `MakeListener`, subscription APIs for event specs and broadcaster masks, stop-listening APIs, `AddEvent`, `Clear`, peek APIs, `GetEvent` variants, and `HandleBroadcastEvent`. `BroadcasterInfo` records an event mask, callback, and user data. Internally it stores weak broadcaster manager refs, a multimap of broadcaster impl weak pointers to info records, an event list, mutexes, and a condition variable.

## Control Flow
Callers create listeners as shared pointers, subscribe to broadcasters, and then block or poll for queued events. Broadcasters deliver events to `HandleBroadcastEvent`, which may invoke callbacks and enqueue events. `GetEventInternal` waits on the condition variable and filters by broadcaster and event mask before optionally removing the event.

## Dependencies
The header depends on `Broadcaster`, `Timeout`, LLDB forward/define headers, and standard condition variable, list, map, memory, mutex, ratio, string, vector, cstddef, and cstdint.

## Integration Points
`Listener` is the receiving side of `Event`/`Broadcaster` and appears in process control, target notifications, command interpreters, hijack/shadow listener behavior, and scripted process metadata through `ProcessInfo`.

## Risks
Concurrency is the main risk: event queues, broadcaster subscriptions, and destruction callbacks must coordinate without deadlocks. Weak broadcaster keys must be cleaned up when broadcasters or managers destruct. Callback return values can alter delivery semantics.

## Test/Build Signals
Tests should cover event filtering, timeout behavior, callback delivery, peek versus consume semantics, broadcaster destruction, manager subscriptions, and listener clear behavior. Build failures impact core async event handling.
