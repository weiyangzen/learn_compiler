# Research: sources/linux/include/rdma/iw_cm.h

## Purpose
This header defines the iWARP connection manager interface used by iWARP providers and RDMA consumers. It exposes connection identifiers, event delivery, connection parameters, and operations for listen, accept, reject, connect, disconnect, and QP attribute initialization.

## Important APIs/Data Structures
Important types are `enum iw_cm_event_type`, `struct iw_cm_event`, `iw_cm_handler`, `iw_event_handler`, `struct iw_cm_id`, `struct iw_cm_conn_param`, and `enum iw_flags`. Public APIs include `iw_create_cm_id`, `iw_destroy_cm_id`, `iw_cm_listen`, `iw_cm_accept`, `iw_cm_reject`, `iw_cm_connect`, `iw_cm_disconnect`, `iw_cm_init_qp_attr`, and `iwcm_reject_msg`.

## Control Flow
Consumers create an `iw_cm_id`, bind address state in the ID, and either listen for `CONNECT_REQUEST` events or actively call `iw_cm_connect`. Providers report events through the registered event handler. Accept/reject/connect calls may synchronously return failure or asynchronously deliver later events, and disconnect remains active until a close event.

## Dependencies
It depends on socket address storage, `rdma/ib_cm.h`, RDMA device/QP attribute types from verbs, and provider callbacks installed in `ib_device_ops` for iWARP connection actions.

## Integration Points
`ib_verbs.h` embeds iWARP provider callbacks in `ib_device_ops`, and `rdma_cm.h` can expose the underlying `iw_cm_id` for RDMA CM users. Port mapping integration is handled separately by `iw_portmap.h`.

## Risks
Event timing is explicitly asynchronous; events may arrive before connect/accept returns. Lifetime mistakes around provider refs, mapped addresses, private data, and close events can cause use-after-free or lost disconnect handling. Soft-iWARP behavior can differ when `IW_F_NO_PORT_MAP` is set.

## Test/Build Signals
Signals include iWARP provider builds, RDMA CM tests over iWARP, active and passive connection setup, reject reason decoding, graceful and abrupt disconnect, QP attribute initialization, and port-mapped versus no-port-map configurations.
