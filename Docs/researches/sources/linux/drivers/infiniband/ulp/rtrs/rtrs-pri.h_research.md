# Research: sources/linux/drivers/infiniband/ulp/rtrs/rtrs-pri.h

## Purpose

This private RTRS header defines the shared wire protocol, common RDMA runtime structures, immediate-data encoding, heartbeat constants, shared helper prototypes, and sysfs stats macro generators used by both client and server modules.

## Important APIs/Data Structures

- Protocol version constants are `RTRS_PROTO_VER_MAJOR`, `RTRS_PROTO_VER_MINOR`, `RTRS_PROTO_VER_STRING`, and packed `RTRS_PROTO_VER`.
- Immediate-data layout reserves 4 bits for `enum rtrs_imm_type` and 28 bits for payload; helper functions include `rtrs_to_imm()`, `rtrs_from_imm()`, `rtrs_to_io_req_imm()`, `rtrs_to_io_rsp_imm()`, and `rtrs_from_io_rsp_imm()`.
- Shared limits include `SERVICE_CON_QUEUE_DEPTH`, `MAX_PATHS_NUM`, `MIN_CHUNK_SIZE`, heartbeat interval/missed count, `RTRS_MAGIC`, and `MAX_SESS_QUEUE_DEPTH`.
- `struct rtrs_rdma_dev_pd`, `struct rtrs_rdma_dev_pd_ops`, and `struct rtrs_ib_dev` manage shared IB device/protection-domain pooling with module-specific init/deinit hooks.
- `struct rtrs_con` is a common connection wrapper for QP, CQ, CM ID, connection id, CQE count, work-request counters, and send-queue availability.
- `struct rtrs_path` is the common per-path base with address storage, session name, UUIDs, connections, device reference, signal interval, and heartbeat state.
- `struct rtrs_iu` is a DMA-mapped information unit buffer with CQE, DMA address, buffer pointer, size, and direction.
- Wire message structs cover connection request/response, info request/response, rkey response, RDMA read request, RDMA write request, RDMA header, and SG descriptors.
- `STAT_STORE_FUNC`, `STAT_SHOW_FUNC`, and `STAT_ATTR` generate read/write sysfs attributes for stats reset/show implementations.

## Control Flow

- Client and server exchange `rtrs_msg_conn_req` and `rtrs_msg_conn_rsp` as RDMA CM private data before QP traffic starts.
- After all connections exist, the client sends `RTRS_MSG_INFO_REQ`; the server returns `RTRS_MSG_INFO_RSP` descriptors describing remote buffers.
- IO requests use RDMA write-with-immediate. Client-to-server immediates encode remote buffer id and offset; server-to-client immediates encode request id, errno, and whether invalidation was used.
- Heartbeat messages use immediate types `RTRS_HB_MSG_IMM` and `RTRS_HB_ACK_IMM` on connection 0 through common heartbeat helpers.
- Optional `RTRS_MSG_NEW_RKEY_F` support lets the server send `RTRS_MSG_RKEY_RSP` messages after invalidating and re-registering server MRs.

## Dependencies

- Includes Linux UUID support and RDMA CM/IB verbs headers.
- Includes public `rtrs.h` for exported API types and address structures.
- Declares functions implemented in `rtrs.c`, including IU allocation/posting, CQ/QP setup, heartbeat, PD pool, and IB device refcount helpers.
- Sysfs stats macros depend on kobject/sysfs helpers being available in the using compilation unit.

## Integration Points

- `rtrs-clt.c` and `rtrs-srv.c` both consume the same message layout, immediate encoding, and common base structures.
- `rtrs.c` implements the prototypes declared here and exports them for client/server modules.
- Sysfs files in client/server modules use `STAT_ATTR` to avoid duplicating reset/show boilerplate.
- Upper-layer modules indirectly rely on these private contracts through the public client/server APIs in `rtrs.h`.

## Risks

- Wire-structure changes are compatibility sensitive. The connection request/response comments document private-data size constraints from RDMA CM.
- Immediate payload packing has hard bit limits. Queue depth, chunk size, errno width, and message id width must stay within the documented masks.
- Endianness conversion is explicit in the implementation; new fields must be added with matching CPU/le/be conversions.
- `struct rtrs_path` is embedded by client and server path structs. Common fields must remain valid across both lifecycles.
- Stats macros generate static symbols, so naming collisions are possible if reused carelessly in a single compilation unit.

## Test/Build Signals

- Build signal: client, server, and common modules compile with matching protocol structs and helper prototypes.
- Protocol signal: major version mismatch is rejected during connection setup, while minor-compatible peers can proceed.
- Runtime signal: encoded immediate values round-trip through client request, server decode, server response, and client completion.
- Parameter signal: server module parameter validation catches queue-depth/chunk-size combinations that cannot fit into immediate data.
