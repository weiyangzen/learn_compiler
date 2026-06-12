# Research: sources/linux/net/rds/rdma_transport.c

## Purpose
`rdma_transport.c` is the module glue for RDS over RDMA/IB. It handles RDMA CM events, creates IPv4 and optional IPv6 listeners, initializes the IB transport, and tears everything down on module exit.

## Important APIs/Data Structures
Public handlers are `rds_rdma_cm_event_handler` and, when IPv6 is enabled, `rds6_rdma_cm_event_handler`. Internal functions include `rds_rdma_cm_event_handler_cmn`, `rds_rdma_listen_init_common`, `rds_rdma_listen_init`, `rds_rdma_listen_stop`, `rds_rdma_init`, and `rds_rdma_exit`. Listener state is held in `rds_rdma_listen_id` and `rds6_rdma_listen_id`.

## Control Flow
Module init calls `rds_ib_init` and then creates RDMA CM listeners. The common CM handler locks the connection CM mutex when a connection context exists, rejects or ignores events during disconnecting state, and dispatches connect request, address resolved, route resolved, established, rejected, error, disconnect, and timewait events to transport callbacks or connection drop helpers. Listener setup creates an RDMA CM id, binds the wildcard address, and starts listening with backlog 128. Module exit stops listeners first, then exits IB transport state.

## Dependencies
This file includes `rds_single_path.h`, `rdma_transport.h`, and `ib.h`. It depends on RDMA CM APIs, the `rds_ib_transport` callback table, and core connection state helpers from `rds.h`.

## Integration Points
IB connection-management functions are reached through `struct rds_transport` callbacks: `cm_handle_connect`, `cm_initiate_connect`, and `cm_connect_complete`. `rdma_transport.h` exposes the handlers to RDMA CM id creation and declares IB init/exit.

## Risks
`trans` is assigned only for `RDMA_NODE_IB_CA` in the visible code, so unsupported node types would leave it uninitialized before connect-event dispatch. Event ordering races are mitigated by checking that `ibic->i_cm_id == cm_id` before initiating connect, but stale CM ids still require careful drop behavior. IPv6 listener failure is logged but not fatal.

## Test/Build Signals
Build signals require RDMA CM and IB verbs support. Runtime signals include listener bind/listen success on `RDS_PORT` and `RDS_CM_PORT`, route resolution with service level derived from TOS, clean handling of rejected connections, and listener destruction before `rds_ib_exit`.
