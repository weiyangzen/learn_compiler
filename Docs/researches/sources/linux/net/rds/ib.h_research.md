# Research: sources/linux/net/rds/ib.h

## Purpose
Declares the RDS/IB transport's core constants, private connection/device structures, wire-private-data layouts, rings, credit helpers, statistics, and cross-file function prototypes.

## Important APIs/Data Structures
- `struct rds_ib_connection` stores RDMA CM id, PD, CQs, tasklets, send/receive rings, DMA headers, ACK state, flow-control credits, cache state, active-side role, vectors, and service level.
- `struct rds_ib_device` stores IB device resources, MR pools, connection/address lists, hardware limits, refcount, and completion-vector load.
- `struct rds_ib_conn_priv_cmn`, `struct rds_ib_connect_private`, and `struct rds6_ib_connect_private` define connection private data for protocol negotiation.
- `struct rds_ib_work_ring`, `struct rds_ib_send_work`, and `struct rds_ib_recv_work` define send/receive work tracking.
- Credit macros pack send and posted credits into one atomic integer.

## Control Flow
This header does not execute code, but it shapes the connection lifecycle: allocation fills `rds_ib_connection`, CM setup creates CQs/QPs and DMA headers, send/receive paths consume rings and credits, completion handlers update ACK/MR state, and shutdown tears the same members down.

## Dependencies
Depends on IB verbs, RDMA CM, tasklets, PCI/slab headers, RDS core types, and RDMA transport declarations. Many prototypes reference helpers implemented across `ib.c`, `ib_cm.c`, `ib_recv.c`, `ib_send.c`, `ib_ring.c`, `ib_rdma.c`, `ib_frmr.c`, and stats/sysctl files.

## Integration Points
Included by every RDS/IB source file. It exposes `rds_ib_transport`, `rds_ib_client`, device get/put helpers, connection management hooks, RDMA MR helpers, receive/send/ring helpers, and module-global device/nodev lists.

## Risks
Structure layout is shared across multiple source files and completion contexts, so field semantic changes have broad impact. Connection private-data structures warn not to reorder fields because they are exchanged with peers. Atomic credit packing assumes `atomic_t` has at least 32 bits. The fallback DMA sync macros can mask API differences in IB headers.

## Test/Build Signals
Build signals include all RDS/IB compilation units agreeing on prototypes, IPv6 private-data variants under `CONFIG_IPV6`, and no missing IB API definitions. Runtime signals come indirectly through connection negotiation, ring accounting, flow control, ACK handling, MR registration, and device lifecycle tests.
