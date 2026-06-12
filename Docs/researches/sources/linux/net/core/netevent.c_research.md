# Research: sources/linux/net/core/netevent.c

## Purpose
`netevent.c` provides a small atomic notifier chain for networking events. It lets kernel subsystems register callbacks and lets event producers fan out notifications.

## Important APIs/Data Structures
- `ATOMIC_NOTIFIER_HEAD(netevent_notif_chain)` is the global notifier chain.
- `register_netevent_notifier()` registers a `struct notifier_block`.
- `unregister_netevent_notifier()` removes a previously registered notifier.
- `call_netevent_notifiers()` invokes all registered callbacks with an event value and pointer.

## Control Flow
Registration and unregistration delegate directly to atomic notifier-chain helpers. Event producers call `call_netevent_notifiers()`, which invokes the chain with the supplied `unsigned long val` and opaque data pointer.

## Dependencies
The file depends on Linux notifier infrastructure, rtnetlink headers, export infrastructure, and the public `<net/netevent.h>` declarations.

## Integration Points
Other networking subsystems include `<net/netevent.h>` to subscribe to or emit network events. The exported GPL symbols make this usable by in-kernel networking code and GPL modules.

## Risks
Atomic notifier chains can run in contexts with limited sleeping guarantees, so callbacks must be written for notifier-chain constraints. The unregister comment names `register_neigh_notifier()` even though this file exposes netevent notifiers; that is documentation drift, not control-flow behavior. Since event payloads are opaque, producers and consumers must agree on the event-specific data contract.

## Test/Build Signals
Build signals are the three `EXPORT_SYMBOL_GPL()` declarations. Runtime signals are successful notifier registration, expected callback ordering/return propagation from `atomic_notifier_call_chain()`, and absence of reuse of a notifier block before unregister completes.
