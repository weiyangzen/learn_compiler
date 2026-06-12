# Research: sources/linux/net/rds/rds.h

## Purpose
`rds.h` is the central internal RDS header. It defines protocol constants, wire headers, connection/socket/message/RDMA data structures, transport callbacks, stats, inline helpers, and cross-file prototypes for the RDS core and transports.

## Important APIs/Data Structures
Key definitions include protocol versions, `RDS_PORT`, `RDS_FRAG_SIZE`, `RDS_MAX_MSG_SIZE`, congestion map sizing, connection states, `struct rds_conn_path`, `struct rds_connection`, `struct rds_header`, extension header structures, `struct rds_incoming`, `struct rds_mr`, `struct rds_message`, `struct rds_transport`, `struct rds_sock`, `struct rds_statistics`, RDMA cookie helpers, checksum helpers, and prototypes for bind, congestion, connection, message, page, receive, send, RDMA, stats, sysctl, threads, and transport modules.

## Control Flow
The header contributes inline control helpers for network namespace access, connection state transitions and reads, RDMA cookie packing/unpacking, message checksum generation/verification, socket buffer accounting, wakeups, and destroy-pending checks. Most functional control flow is implemented in the corresponding `.c` files listed by prototype sections.

## Dependencies
It includes kernel socket, scatterlist, highmem, RDMA CM, mutex, public RDS UAPI, rhashtable, refcount, IPv6, and `info.h` definitions. Almost every listed source file depends on this header for shared RDS contracts.

## Integration Points
`struct rds_transport` is the main integration boundary between core send/receive/connection logic and concrete transports such as IB and loopback. `struct rds_message` and `struct rds_incoming` are shared between send, receive, loopback, message memory management, and RDMA code. The prototypes here are the internal linkage map for the RDS subsystem.

## Risks
Because this header defines shared layout and callback contracts, small changes can have broad ABI-like effects inside the module. The single-path compatibility macros in `rds_single_path.h` assume path zero semantics for non-multipath transports. Extension header space is fixed at 16 bytes, making optional metadata easy to exhaust. Stats macros use `get_cpu`/`put_cpu` and require per-CPU fields to remain consistent with exporters.

## Test/Build Signals
Any edit to this header should trigger broad RDS builds across TCP, IB/RDMA, IPv6, zerocopy, and multipath configurations. Runtime signals should cover normal send/receive, RDMA operations, loopback, connection reset, info getsockopt, congestion, and namespace teardown.
