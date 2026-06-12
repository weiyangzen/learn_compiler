# Research: sources/linux/include/net/dcbevent.h

## Purpose
`dcbevent.h` declares the notifier interface for Data Center Bridging events.

## Important APIs/data structures
It defines `enum dcbevent_notif_type` with `DCB_APP_EVENT`, and the APIs `register_dcbevent_notifier`, `unregister_dcbevent_notifier`, and `call_dcbevent_notifiers`.

## Control flow
When `CONFIG_DCB` is enabled, consumers register notifier blocks and DCB code calls the notifier chain for events. When disabled, all functions are inline stubs returning zero.

## Dependencies
It depends on notifier blocks and the DCB config option.

## Integration points
The header integrates DCB application priority/state changes with interested networking drivers or subsystems through a notifier chain.

## Risks
With `CONFIG_DCB` disabled, event registration appears successful but no notifications occur. Consumers must tolerate no-op behavior and notifier callbacks must handle event payloads consistently.

## Test/build signals
Build signals are `CONFIG_DCB` enabled and disabled builds. Runtime signals include notifier registration/unregistration and receipt of `DCB_APP_EVENT` notifications.
