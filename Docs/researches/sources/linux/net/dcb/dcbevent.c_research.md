# Research: sources/linux/net/dcb/dcbevent.c

## Purpose
`dcbevent.c` implements a small exported notifier-chain service for Data Center Bridging events. It lets interested kernel users register callbacks and lets DCB code broadcast event notifications.

## Important APIs/Data Structures
The central structure is the static `ATOMIC_NOTIFIER_HEAD(dcbevent_notif_chain)`. Exported APIs are `register_dcbevent_notifier()`, `unregister_dcbevent_notifier()`, and `call_dcbevent_notifiers()`.

## Control Flow
Registration and unregistration directly delegate to `atomic_notifier_chain_register()` and `atomic_notifier_chain_unregister()`. Event delivery calls `atomic_notifier_call_chain()` with the event value and caller-supplied data pointer.

## Dependencies
The file depends on Linux notifier-chain APIs, export-symbol support, rtnetlink headers, and the public `net/dcbevent.h` declarations.

## Integration Points
`dcbnl.c` calls `call_dcbevent_notifiers()` when DCB application entries are added, replaced, or deleted. Drivers or other networking components can register notifier blocks through the exported APIs to track DCB application configuration changes.

## Risks
Atomic notifier chains run callbacks in constrained contexts compared with blocking notifiers, so callback implementations must avoid sleeping unless their caller context permits it. Event payload interpretation is external to this file, so producers and consumers must agree on the object type carried in `void *v`.

## Test/Build Signals
Build should confirm the exported symbols match declarations in `net/dcbevent.h`. Runtime validation can register a test notifier, trigger DCB app changes through `dcbnl.c`, and verify callback ordering and unregister behavior.
