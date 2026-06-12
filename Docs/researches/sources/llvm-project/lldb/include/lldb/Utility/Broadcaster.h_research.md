# Research: sources/llvm-project/lldb/include/lldb/Utility/Broadcaster.h

## Purpose

`Broadcaster.h` declares LLDB's event broadcasting infrastructure: broadcasters emit bitmask events, listeners subscribe or hijack events, and a manager can connect listeners to broadcaster classes.

## Important APIs and Data Structures

- `BroadcastEventSpec` pairs a broadcaster class string with event bits and can test containment.
- `BroadcasterManager` maps event specs to listeners and signs listeners up for matching broadcasters.
- `Broadcaster` exposes event emission, listener registration/removal, event names, primary listener, hijack/restore support, and manager check-in.
- `BroadcasterImpl` stores listeners, event names, primary listener, hijacking listeners/masks, and listener mutex.

## Control Flow

Broadcasters dispatch public calls to `BroadcasterImpl`. Listeners acquire event bits, and events are delivered to matching listeners. A primary listener receives events first and forwards after removal handling; hijacking temporarily redirects matching events to a hijack listener.

## Dependencies

The header depends on LLDB event/listener forward declarations, streams, shared/weak pointers, LLVM string refs/small vectors, maps, sets, vectors, and mutexes.

## Integration Points

Processes, targets, debuggers, communications layers, and command interpreters use broadcasters for asynchronous state changes. Hijacking is used by private operations such as expression evaluation to absorb process events.

## Risks

Only one listener can own a broadcaster event bit in the normal listener path, so registration conflicts must be handled. Primary/hijack interactions are subtle and order-dependent. Weak broadcaster impl pointers allow listeners/events to outlive broadcasters, but callers must handle expired broadcasters.

## Test/Build Signals

Signals include listener bit acquisition/release, unique event broadcasting, primary listener forwarding, hijack restoration, manager sign-up by class/event spec, and no races under concurrent listener mutation.
