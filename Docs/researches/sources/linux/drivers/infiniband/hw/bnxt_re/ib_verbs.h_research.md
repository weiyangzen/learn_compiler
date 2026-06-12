# Research: sources/linux/drivers/infiniband/hw/bnxt_re/ib_verbs.h

## Purpose
`ib_verbs.h` defines the private RDMA object wrappers and callback prototypes used by `bnxt_re` verbs implementation. It is the interface between RDMA core objects and the driver's qplib-backed state.

## Important APIs/Data Structures
- Object wrappers embed RDMA core objects and qplib objects: `bnxt_re_pd`, `bnxt_re_ah`, `bnxt_re_srq`, `bnxt_re_qp`, `bnxt_re_cq`, `bnxt_re_mr`, `bnxt_re_mw`, `bnxt_re_ucontext`, and `bnxt_re_flow`.
- `struct bnxt_re_fence_data` stores legacy fence MR/MW and a prebuilt bind WQE.
- `struct bnxt_re_user_mmap_entry` extends `rdma_user_mmap_entry` with driver context, physical/virtual memory offset, and `enum bnxt_re_mmap_flag`.
- `struct bnxt_re_dbr_obj` tracks DBR DPI objects and use count.
- Inline helpers compute send/receive WQE sizes, initialize queue depths with optional power-of-two rounding, check variable-WQE support, convert port numbers, and insert mmap entries.
- The prototype list covers device, port, GID, PD, AH, SRQ, QP, CQ, MR/MW, user context, flow, mmap, MAD, CQ locking, and mmap-entry helpers.

## Control Flow
Most logic is implemented in `ib_verbs.c`; this header provides compile-time structure layout and inline decisions. `bnxt_re_init_depth()` rounds queue depths to a power of two unless the user context requested pow2-disabled behavior. `bnxt_re_is_var_size_supported()` chooses variable WQE support from user context capability when available or chip mode for kernel resources.

## Dependencies
The header relies on RDMA core types, qplib queue/MR/CQ/QP structures, firmware WQE header structures, and local `bnxt_re_dev` declarations from include context. It is included by verbs implementation and debugfs code that needs QP/CQ object fields.

## Integration Points
RDMA core allocates embedded `ib_*` objects, then the driver retrieves its wrapper with `container_of()` in the callback implementations. qplib fields inside these wrappers are passed to firmware/resource helpers. Mmap entries created through the declared helper are consumed by `bnxt_re_mmap()` and freed through `bnxt_re_mmap_free()`.

## Risks
- Wrapper layout is central to all `container_of()` conversions; embedding changes can break callbacks if not coordinated.
- Inline WQE-size formulas must match hardware/qplib expectations for static and variable WQE modes.
- Capability bits in `bnxt_re_ucontext.cmask` affect queue sizing and WQE layout, so ABI negotiation must set them consistently.
- Hash entries for CQ/SRQ toggle pages require lifecycle coordination with create/destroy paths.

## Test/Build Signals
Compiler coverage checks that every prototype matches `ib_verbs.c` definitions and operation-table users. Runtime coverage comes from exercising every RDMA resource type, especially user vs kernel QP/CQ/SRQ creation, variable-WQE negotiation, mmap entry insertion/freeing, and CQ locking around shared send/receive CQs.
