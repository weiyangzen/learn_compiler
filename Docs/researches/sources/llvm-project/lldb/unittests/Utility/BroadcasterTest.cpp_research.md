# Research: sources/llvm-project/lldb/unittests/Utility/BroadcasterTest.cpp

## Purpose
Checks basic event broadcasting and listener registration lifetime for LLDB's broadcaster/listener event system.

## Important APIs/Data Structures
Uses `Broadcaster`, `Listener`, `EventSP`, listener shared pointers, event masks, `StartListeningForEvents`, `BroadcastEvent`, `GetEvent`, and `EventTypeHasListeners`.

## Control Flow
The first test registers one listener, sends an event, then adds a second listener in an inner scope and verifies both receive matching events. After the second listener leaves scope, the first listener continues receiving. The second test checks `EventTypeHasListeners` before, during, and after a scoped listener registration.

## Dependencies
Depends on `lldb/Utility/Broadcaster.h`, `Event.h`, `Listener.h`, `Predicate.h`, `<thread>`, and GTest.

## Integration Points
Protects event delivery used by process state changes, asynchronous debugger notifications, and subsystem signaling.

## Risks
Listener lifetime and mask routing are subtle. The test's second-listener event type assertion reflects current event mask delivery behavior and can reveal changes in broadcaster fan-out semantics.

## Test/Build Signals
Included in `UtilityTests`. Failure suggests registration cleanup, mask matching, or listener queue behavior regressed.
