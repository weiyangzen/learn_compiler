# Research: sources/linux/net/tipc/topsrv.h

## Purpose

`topsrv.h` declares the small cross-file interface to the TIPC topology server. It exposes event queueing and kernel subscription helpers while hiding the server and connection implementation in `topsrv.c`.

## Important APIs/Data Structures

- `TIPC_SERVER_NAME_LEN` defines topology server name buffer sizing.
- `TIPC_SUB_CLUSTER_SCOPE`, `TIPC_SUB_NODE_SCOPE`, and `TIPC_SUB_NO_STATUS` define topology subscription filter bits used by subscription matching and event behavior.
- `tipc_topsrv_queue_evt()` queues a topology event to a server connection.
- `tipc_topsrv_kern_subscr()` creates an in-kernel topology subscription for a local port and returns a connection id.
- `tipc_topsrv_kern_unsubscr()` cancels a kernel subscription by connection id.

## Control Flow

Subscription code calls `tipc_topsrv_queue_evt()` whenever a subscription matches a publication event or times out. Kernel users call `tipc_topsrv_kern_subscr()` to create a subscription without a userspace socket, then later call `tipc_topsrv_kern_unsubscr()` to remove it.

## Dependencies

The header includes `core.h` for TIPC core types and constants. It depends on UAPI topology structures such as `struct tipc_event` being available through the included core path.

## Integration Points

- `subscr.c` uses event queueing for all subscription notifications.
- `subscr.h` includes this header because subscriptions store topology-server connection ids and deliver through this interface.
- `topsrv.c` implements the declarations and bridges them to socket delivery or local kernel delivery.

## Risks

- Filter bit values must stay aligned with subscription matching logic in `subscr.c`.
- Kernel subscribers depend on connection ids remaining valid until explicit unsubscribe or connection cleanup.
- Event queueing can fail silently if the connection no longer exists.

## Test/Build Signals

- Compilation validates all topology server callers against the declared signatures.
- Kernel subscription creation, event delivery, and unsubscribe behavior exercise the full header contract.
