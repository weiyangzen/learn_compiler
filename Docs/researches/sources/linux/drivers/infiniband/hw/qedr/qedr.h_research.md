# Research: sources/linux/drivers/infiniband/hw/qedr/qedr.h

## Purpose
`qedr.h` is the central private header for the qedr RDMA provider. It defines driver-wide constants, logging macros, hardware-derived limits, device/resource structures, queue shadow state, iWARP endpoint/listener structures, and container helpers used by `main.c`, verbs code, and connection-manager files.

## Important APIs/Data Structures
- Global macros: `QEDR_NODE_DESC`, `IS_IWARP`, `IS_ROCE`, debug module labels, `QEDR_CQ_MAGIC_NUMBER`, `FW_PAGE_SHIFT`, `QEDR_PORT`, PKey constants, and queue/CQ sizing formulas.
- Device state: `struct qedr_dev` contains `ib_device`, QED handles, PCI/netdev pointers, RDMA ops/context, CNQs, doorbell/DPI information, SGID table, GSI state, protocol type, xarrays, iWARP workqueue, MTU, and Ethernet state.
- Capability cache: `struct qedr_device_attr` mirrors QED RDMA device capabilities consumed by query and object-creation paths.
- Queue objects: `struct qedr_cnq`, `struct qedr_pbl`, `struct qedr_pbl_info`, `struct qedr_userq`, `struct qedr_cq`, `struct qedr_qp_hwq_info`, and `struct qedr_srq_hwq_info` describe completion notification queues, PBLs, user queues, CQs, QP queues, and SRQ queues.
- RDMA objects: `struct qedr_ucontext`, `qedr_pd`, `qedr_xrcd`, `qedr_cq`, `qedr_srq`, `qedr_qp`, `qedr_ah`, `qedr_mr`, and `qedr_user_mmap_entry` embed ib_core objects and add hardware/private state.
- Inline helpers: `qedr_inc_sw_cons`, `qedr_inc_sw_prod`, `qedr_get_dmac`, `get_qedr_*` container helpers, and QP capability helpers for SQ/RQ/SRQ presence.

## Control Flow
This header mostly defines state and inline helpers. The active inline flow increments queue producer/consumer indexes modulo `max_wr`, resolves destination MACs from AH GRH data, casts ib_core objects back to qedr private objects, and determines whether a QP type owns SQ/RQ storage.

## Dependencies
- Includes Linux PCI, xarray, completion, QED common/chain/RDMA/QEDE headers, RoCE common definitions, RDMA address helpers, and the local `qedr_hsi_rdma.h` hardware-interface layout.
- Uses RDMA core object types and QED firmware/HW constants such as `ROCE_REQ_MAX_SINGLE_SQ_WQE_SIZE`, `RDMA_RING_PAGE_SIZE`, `RDMA_MAX_SGE_PER_RQ_WQE`, and CQE flag fields.

## Integration Points
- All listed qedr `.c` files include this header, making it the shared schema for resource ownership and state transitions.
- `main.c` fills `qedr_dev` and `qedr_device_attr`; verbs code allocates and manipulates CQ/QP/SRQ/MR/user structures; RoCE CM uses GSI queue fields; iWARP CM uses endpoint/listener structs, QP krefs, completions, and xarray QP lookup.
- The `INIT_RDMA_OBJ_SIZE` registrations in `main.c` rely on embedded ib_core members defined here.

## Risks
- Structure layout is ABI-adjacent for embedded ib_core objects; `struct qedr_qp` explicitly requires `ibqp` first.
- Queue limit macros combine hardware constants and element sizes; incorrect updates can allow over-large queues or under-allocate PBLs.
- Shared fields such as `gsi_qp`, `gsi_sqcq`, `qps`, `srqs`, and iWARP flags require consistent locking discipline across files.
- Inline `qedr_get_ipv4_from_gid` is in another header, but this file's `qedr_get_dmac` assumes GRH and DMAC information are present and rejects zero DGIDs.

## Test/Build Signals
- Build signal: any mismatch with QED or RDMA core headers will appear as compile errors across multiple qedr objects.
- Runtime signal: object create/destroy tests exercise embedded object container helpers and queue ownership helpers.
- Data-path signal: send/recv/CQ tests validate producer/consumer helpers and queue sizing assumptions.
- iWARP and RoCE modes should both be tested because many fields are protocol-specific but share the same `qedr_dev` and `qedr_qp` structures.
