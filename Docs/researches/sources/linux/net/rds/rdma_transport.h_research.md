# Research: sources/linux/net/rds/rdma_transport.h

## Purpose
`rdma_transport.h` declares the RDMA transport constants and entry points shared by the RDS RDMA CM module and the IB transport implementation.

## Important APIs/Data Structures
It defines `RDS_CM_PORT`, `RDS_RDMA_RESOLVE_TIMEOUT_MS`, `RDS_RDMA_REJ_INCOMPAT`, declares IPv4/IPv6 RDMA CM event handlers, and exposes `rds_ib_transport`, `rds_ib_init`, and `rds_ib_exit`.

## Control Flow
There is no executable flow in the header. It supports module init by letting `rdma_transport.c` initialize IB state and register CM handlers, and supports RDMA CM callbacks by providing handler prototypes.

## Dependencies
The header includes RDMA verbs, RDMA CM, and `rds.h`. Any includer must build in an environment with RDMA core headers available.

## Integration Points
`rdma_transport.c` uses all constants and declarations here. IB implementation files provide the external transport table and init/exit functions referenced by the module glue.

## Risks
Port constants encode interoperability behavior: IPv6 RDMA CM uses `RDS_CM_PORT` while legacy compatibility retains `RDS_PORT` in `rds.h`. Reject reason `RDS_RDMA_REJ_INCOMPAT` is explicitly legacy-specific, so future protocol negotiation should not overload it casually.

## Test/Build Signals
Build checks should catch missing RDMA headers or mismatched handler prototypes. Runtime validation comes from successful IPv4 and IPv6 listener setup and correct handling of legacy incompatible reject data.
