# Research: sources/linux/net/tipc/subscr.h

## Purpose

`subscr.h` declares the TIPC topology subscription contract shared by the subscription implementation, topology server, and name table. It also centralizes endian conversion helpers for subscription and event fields.

## Important APIs/Data Structures

- `TIPC_MAX_SUBSCR` and `TIPC_MAX_PUBL` define topology service limits.
- `struct tipc_subscription` stores the host-endian subscription copy, event template, kref, namespace pointer, timer, name-table list node, subscriber list node, topology-server connection id, inactive flag, and spinlock.
- Subscription APIs: `tipc_sub_subscribe()`, `tipc_sub_unsubscribe()`, `tipc_sub_report_overlap()`, `tipc_sub_get()`, and `tipc_sub_put()`.
- Topology server per-net hooks: `tipc_topsrv_init_net()` and `tipc_topsrv_exit_net()`.
- `TIPC_FILTER_MASK` identifies filter bits used to infer native vs swapped user byte order.
- `tipc_sub_read()`, `tipc_sub_write()`, and `tipc_evt_write()` read or write fields in the user's expected endian format.

## Control Flow

Topology-server receive code passes raw subscription records into `tipc_sub_subscribe()`. Subscription code stores host-endian values for matching and preserves event-template byte order for later delivery. Name-table events call `tipc_sub_report_overlap()`. Unsubscribe and timeout paths use kref and timer/list fields defined here to manage object lifetime.

## Dependencies

The header includes `topsrv.h` because event delivery is tied to topology-server connections. It forward-declares `struct publication`, `struct tipc_subscription`, and `struct tipc_conn` and depends on TIPC UAPI structures such as `struct tipc_subscr` and `struct tipc_event` through included TIPC headers.

## Integration Points

- `subscr.c` owns the subscription implementation.
- `topsrv.c` stores subscriptions on each connection and calls subscribe/unsubscribe APIs.
- The name table stores subscriptions on service lists and calls overlap reporting.
- Net namespace initialization reaches the topology server through the declarations in this header.

## Risks

- The endian macros rely on filter-mask heuristics; future filter bits must preserve this behavior or update the mask.
- `struct tipc_subscription` exposes synchronization and list fields to multiple TIPC components, increasing the need for consistent lock ownership.
- The max subscription constants are service-wide resource limits; mismatched accounting can allow leaks or premature rejection.

## Test/Build Signals

- Compilation validates shared declarations across subscription, topology server, and name-table users.
- Runtime tests should cover native-endian and swapped subscription records, cancellation, timeout, scope filters, and publication overlap events.
