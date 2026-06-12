# Research: sources/linux/include/rdma/rdma_cm.h

## Purpose
This header declares the kernel RDMA Connection Manager API. It provides address and route resolution, connection setup/teardown, multicast join/leave, QP association, and event handling across IB, RoCE, and iWARP.

## Important APIs/Data Structures
Key types include `enum rdma_cm_event_type`, `struct rdma_addr`, `struct rdma_route`, `struct rdma_conn_param`, `struct rdma_ud_param`, `struct rdma_cm_event`, `rdma_cm_event_handler`, and `struct rdma_cm_id`. Public APIs include `rdma_create_id`, `rdma_destroy_id`, `rdma_bind_addr`, `rdma_resolve_addr`, `rdma_resolve_route`, `rdma_resolve_ib_service`, `rdma_create_qp`, `rdma_init_qp_attr`, `rdma_connect`, ECE variants, `rdma_listen`, `rdma_accept`, `rdma_reject`, `rdma_disconnect`, multicast operations, service/reuse/AF settings, reject-data helpers, `rdma_read_gids`, and `rdma_iw_cm_id`.

## Control Flow
Active side: create ID, optionally restrict node type and set service options, resolve address, resolve route/service, create or prepare a QP, connect, then handle established/reject/disconnect events. Passive side: create ID, bind address, listen, receive connect request events, accept or reject, and tear down on disconnect or device removal. Event handlers are serialized on the ID lock and may sleep.

## Dependencies
It depends on socket address types, `rdma/ib_addr.h`, `rdma/ib_sa.h`, RDMA CM UAPI, verbs QP/AH/GID types, workqueues, and iWARP CM for iWARP-backed IDs.

## Integration Points
It is the primary ULP-facing connection layer for RDMA transports. It integrates with the IB SA for path/service records, with verbs for QP state and AH attributes, with iWARP CM via `rdma_iw_cm_id`, and with net namespaces through ID creation.

## Risks
CM operations are asynchronous and cancellation-sensitive; destroying IDs cancels in-flight work. Users must destroy associated QPs before IDs, handle device removal events by releasing resources, and avoid assuming GID/path data before binding. Compatibility APIs such as `rdma_read_gids` are retained for old users but should not guide new code.

## Test/Build Signals
Signals include RDMA CM module builds, active/passive connection tests over IB/RoCE/iWARP, address and route resolution failures, ECE negotiation, reject reason/private data paths, multicast join/leave events, device removal cleanup, and QP auto-transition tests.
