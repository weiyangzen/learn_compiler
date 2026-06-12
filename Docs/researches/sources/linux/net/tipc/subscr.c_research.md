# Research: sources/linux/net/tipc/subscr.c

## Purpose

`subscr.c` implements TIPC topology subscription objects. It validates subscription requests, registers them with the name table, reports matching publication overlap events, handles subscription timeouts, and manages subscription references.

## Important APIs/Data Structures

- `struct tipc_subscription` is defined in `subscr.h` and contains the host-endian subscription, event template, timer, locks, list nodes, net namespace, connection id, inactive flag, and kref.
- `tipc_sub_subscribe()` allocates and registers a subscription.
- `tipc_sub_unsubscribe()` removes a subscription from the name table, cancels its timer, unlinks it from the subscriber, and drops the reference.
- `tipc_sub_report_overlap()` reports publication up/down events when a publication overlaps the subscribed range and passes filter constraints.
- `tipc_sub_get()` and `tipc_sub_put()` wrap kref management.
- Internal helpers include `tipc_sub_send_event()`, `tipc_sub_check_overlap()`, `tipc_sub_timeout()`, and the kref release callback.

## Control Flow

A subscriber submits a `struct tipc_subscr` through the topology server. `tipc_sub_subscribe()` reads user-endian fields through `tipc_sub_read()`, rejects invalid filters or reversed ranges, allocates a subscription, stores both the event-template copy and host-endian fields, initializes the lock and kref, and registers with `tipc_nametbl_subscribe()`. If the timeout is finite, it arms `tipc_sub_timeout()`.

When the name table observes a publication event, it calls `tipc_sub_report_overlap()`. The function checks range overlap, event filter requirements, and node/cluster scope filters. It then locks the subscription, fills event fields in the subscriber's byte order, and queues the event to the topology server by connection id.

On timeout, `tipc_sub_timeout()` sends a timeout event with no publication, marks the subscription inactive, and leaves final deletion to unsubscribe/connection cleanup. `tipc_sub_unsubscribe()` unregisters from the name table, synchronously deletes the timer when needed, removes the subscription list node, and drops the kref.

## Dependencies

- `name_table.h` supplies subscription registration and unregistration.
- `subscr.h` supplies the subscription structure and byte-order helper macros.
- `topsrv.h` supplies `tipc_topsrv_queue_evt()` for event delivery.
- Kernel timers, spinlocks, lists, allocation, and kref provide object lifetime and synchronization.

## Integration Points

- `topsrv.c` creates subscriptions from user or kernel topology requests and owns the subscriber list.
- The TIPC name table calls `tipc_sub_report_overlap()` for publication changes.
- Event delivery returns through `tipc_topsrv_queue_evt()`, which either writes to a topology socket or injects a kernel event to a local port.

## Risks

- User byte order is inferred from filter bits; malformed legacy subscriptions can produce incorrect reads or writes.
- Timer, publication, and unsubscribe paths all interact with `inactive` and `lock`, so event suppression depends on correct locking.
- `tipc_sub_unsubscribe()` removes `sub_list`; callers must not unsubscribe the same object twice.
- Scope filtering is subtle because cluster and node filters exclude different publication scopes.

## Test/Build Signals

- Build coverage requires name-table and topology-server symbols.
- Functional signals include subscribing to a service range, receiving publication events, canceling a subscription, and receiving timeout events for finite timeouts.
- Invalid filter combinations and lower-greater-than-upper ranges should be rejected with warnings.
