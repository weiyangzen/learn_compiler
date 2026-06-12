# Research: sources/linux/net/rds/ib_cm.c

## Purpose
Implements RDS/IB RDMA CM connection setup, protocol negotiation, CQ/QP allocation, completion tasklets, active/passive connect handling, shutdown, and per-connection private allocation/free.

## Important APIs/Data Structures
- `rds_ib_cm_connect_complete()` finalizes a connection after RDMA CM establishment.
- `rds_ib_cm_handle_connect()` handles passive incoming connection requests.
- `rds_ib_cm_initiate_connect()` handles active outgoing connection attempts.
- `rds_ib_conn_path_connect()` creates CM ids and starts address resolution.
- `rds_ib_conn_path_shutdown()` tears down CM/QP/CQ/DMA/ring state.
- `rds_ib_setup_qp()` allocates CQs, QP, DMA headers, send/recv work arrays, and ACK resources.
- `rds_ib_conn_alloc()` and `rds_ib_conn_free()` manage `struct rds_ib_connection`.

## Control Flow
Active connect creates an RDMA CM id, fills source/destination sockaddr from IPv4-mapped or IPv6 addresses, and resolves the address. When initiating, it assumes protocol 4.1, sets flow-control advertisement, sets up QP resources, fills private data, and calls `rdma_connect_locked()`. Passive handling validates protocol compatibility from private data, extracts addresses and TOS, finds link-local ifindex when necessary, creates/fetches an RDS connection, transitions it to connecting, adopts the incoming CM id, sets up QP resources, fills response parameters, and accepts or rejects the request.

Connection completion reads peer private data, negotiates protocol/flow control, initializes send/receive rings, posts receives, updates local IB address cache, processes piggyback ACK, and calls `rds_connect_complete()`. CQ callbacks schedule send/receive tasklets that poll completions, dispatch send/MR/receive handlers, update ACKs, and trigger further sends. Shutdown disconnects, flushes MR state, waits for rings and fast-reg work to drain, kills tasklets, destroys QP/CQs/CM id, frees DMA resources and work arrays, clears ACK/credit state, and returns the connection to nodev state.

## Dependencies
Depends on RDMA CM, IB verbs, RDS connection state machine, IB send/recv/ring/MR helpers, stats, sysctls, IPv6 address helpers, and device tracking from `ib.c`.

## Integration Points
Referenced by `rds_ib_transport` callbacks in `ib.c` and RDMA transport event handlers. It calls `rds_conn_create()`, `rds_connect_complete()`, `rds_conn_drop()`, send ACK/drop helpers, and device add/remove connection helpers.

## Risks
Connect races are expected and handled by state transitions, backoff, and stale connection drops. Resource setup has many partial-failure labels and must avoid leaving `ERR_PTR` or stale CQ/QP pointers. Shutdown waits on fast-reg, signaled sends, and receive ring emptiness; missed completions can stall teardown. Private-data parsing must handle old peers and unaligned ACK fields.

## Test/Build Signals
Build requires RDMA CM and IB verbs. Runtime signals include active and passive IPv4/IPv6 connects, incompatible protocol rejection, flow-control negotiation, CQ tasklet completions, QP event fatal reconnects, partial setup failure injection, shutdown after failed/half-open connections, fast-reg drain, and connect-race statistics.
