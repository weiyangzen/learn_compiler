# Research: sources/linux/drivers/misc/vmw_vmci/vmci_event.c

## Purpose
`vmci_event.c` implements the in-kernel VMCI event subscription and dispatch system. It receives event datagrams, validates event IDs and payload sizes, and invokes subscribers registered for the event type.

## Important APIs/Data Structures
- `struct vmci_subscription` stores subscription ID, event number, callback, callback data, and list node.
- `subscriber_array[VMCI_EVENT_MAX]` stores one subscriber list per event.
- `subscriber_mutex` serializes subscribe/unsubscribe and ID lookup.
- `vmci_event_init()` initializes subscriber lists.
- `vmci_event_exit()` frees remaining subscriptions at module unload and warns if any remain.
- `vmci_event_dispatch()` validates and dispatches event datagrams.
- `vmci_event_subscribe()` and `vmci_event_unsubscribe()` are exported APIs.

## Control Flow
Subscribing validates event/callback/output pointer, allocates a subscription, then tries up to `VMCI_EVENT_MAX_ATTEMPTS` to allocate a non-duplicate subscription ID under `subscriber_mutex`. The subscription is inserted with RCU list primitives.

Dispatch casts the datagram to `struct vmci_event_msg`, validates payload bounds and event validity, then calls `event_deliver()`. Delivery uses `array_index_nospec()` before indexing the subscriber array and invokes callbacks inside an RCU read-side section.

Unsubscribe finds the subscription under the mutex, removes it with `list_del_rcu()`, then frees it with `kvfree_rcu_mightsleep()` after readers drain.

## Dependencies
This file depends on VMCI public definitions/API, Linux list/module/nospec/sched/slab/RCU primitives, and local `vmci_driver.h` and `vmci_event.h`.

## Integration Points
- `vmci_driver.c` initializes and exits the event subsystem.
- `vmci_datagram.c` dispatches hypervisor-to-host event datagrams to `vmci_event_dispatch()`.
- `vmci_guest.c` subscribes to `VMCI_EVENT_CTX_ID_UPDATE` and dispatches inbound hypervisor events.
- `vmci_context.c` and `vmci_queue_pair.c` generate event datagrams for context removal and queue-pair attach/detach.
- External VMCI clients can subscribe to events through exported symbols.

## Risks
- Subscriber callbacks run under RCU and must not sleep; the API comment explicitly documents this.
- `vmci_event_subscribe()` writes `*new_subscription_id` even when allocation of a unique ID fails, so callers must check the result.
- Event payload validation is generic; specific event payload consumers must validate their own expected payload layout.
- Module unload warns and frees leftover subscriptions, but normal clients should unregister before exit.

## Test/Build Signals
- Build validates exported subscription APIs.
- Tests should cover valid/invalid event IDs, payload bounds, multiple subscribers, unsubscribe during dispatch, and no-sleep callback expectations via lockdep where possible.
