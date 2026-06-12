# Research: sources/linux/include/trace/events/notifier.h

## Purpose
Defines the `notifier` trace system for notifier-chain registration, unregistration, and callback execution.

## Important APIs/Data Structures
`DECLARE_EVENT_CLASS(notifier_info)` backs `notifier_register`, `notifier_unregister`, and `notifier_run`, recording notifier block pointer, callback pointer, priority, and return value where applicable.

## Control Flow
Notifier infrastructure emits events when blocks are added or removed and when callbacks run. The event class snapshots function pointers and metadata so callback ordering and failures can be reconstructed.

## Dependencies
Includes `linux/tracepoint.h`; relies on `struct notifier_block` layout being visible to callers.

## Integration Points
Used by generic notifier chains to expose lifecycle and dispatch details under the `notifier` namespace, useful for debugging subsystem event propagation.

## Risks
Pointer values reveal kernel addresses or symbolizable callback identities. Incorrect use after unregister can make pointer interpretation misleading. Callback-heavy chains can emit many events.

## Test/Build Signals
Build verifies class/event signatures. Runtime validation is enabling notifier events while registering a notifier and triggering a chain, then observing callback order and return codes.
