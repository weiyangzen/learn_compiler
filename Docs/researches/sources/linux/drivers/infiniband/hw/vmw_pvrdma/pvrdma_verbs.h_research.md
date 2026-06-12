# Research: sources/linux/drivers/infiniband/hw/vmw_pvrdma/pvrdma_verbs.h

## Purpose
This header defines PVRDMA verb-level ABI types and declares the driver's RDMA core verb callbacks. It is shared by device ABI definitions and implementation files.

## Important APIs/Data Structures
It defines PVRDMA GIDs, link layer, MTU, port state/caps/width/speed, port attributes, global route headers, AH attributes, CQ notify flags, QP caps/type/state/attribute masks/attributes, SRQ attributes, send/access flags, and many verb callback prototypes. The declared callbacks cover device/port/GID/P_Key queries, ucontext, mmap, PD, MR, CQ, AH, SRQ, QP, send, and receive operations.

## Control Flow
The header has no runtime flow; it establishes the type vocabulary used when commands and WQEs cross between RDMA core semantics and PVRDMA device semantics.

## Dependencies
It includes Linux types and is included by both `pvrdma_dev_api.h` and `pvrdma.h`. Implementations also rely on RDMA core headers for the callback argument types.

## Integration Points
`pvrdma_main.c` binds the declared callbacks into `ib_device_ops`; object-specific source files implement them. `pvrdma_dev_api.h` embeds many of these structs inside command payloads.

## Risks
Enum numeric compatibility with RDMA core is assumed by several cast-based conversions in `pvrdma.h`. Changing these values requires coordinated updates to conversion helpers and the device ABI.

## Test/Build Signals
Compile all PVRDMA implementation files to validate prototypes and layouts. Runtime signals are successful conversion of queried QP/port/AH attributes and correct WQE/CQE interpretation.
