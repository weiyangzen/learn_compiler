# Research: sources/linux/drivers/infiniband/hw/ocrdma/ocrdma_verbs.h

## Purpose
`ocrdma_verbs.h` declares the OCRDMA provider's verbs entry points. It is the contract used by the driver registration code to attach OCRDMA object operations to ib_core.

## Important APIs/Data Structures
- Query operations: `ocrdma_query_device`, `ocrdma_query_port`, `ocrdma_query_protocol`, and `ocrdma_query_pkey`.
- Context and mmap operations: `ocrdma_alloc_ucontext`, `ocrdma_dealloc_ucontext`, and `ocrdma_mmap`.
- Protection-domain operations: `ocrdma_alloc_pd` and `ocrdma_dealloc_pd`.
- CQ operations: `ocrdma_create_cq`, `ocrdma_resize_cq`, `ocrdma_destroy_cq`, `ocrdma_poll_cq`, and `ocrdma_arm_cq`.
- QP operations: `ocrdma_create_qp`, `_ocrdma_modify_qp`, `ocrdma_modify_qp`, `ocrdma_query_qp`, `ocrdma_destroy_qp`, and `ocrdma_del_flush_qp`.
- SRQ operations: `ocrdma_create_srq`, `ocrdma_modify_srq`, `ocrdma_query_srq`, `ocrdma_destroy_srq`, and `ocrdma_post_srq_recv`.
- MR/data-path operations: `ocrdma_post_send`, `ocrdma_post_recv`, `ocrdma_dereg_mr`, `ocrdma_get_dma_mr`, `ocrdma_reg_user_mr`, `ocrdma_alloc_mr`, and `ocrdma_map_mr_sg`.

## Control Flow
This header has no runtime control flow. Compile-time control flow is through inclusion by OCRDMA implementation and registration files so C translation units can call or publish the verbs functions.

## Dependencies
- Requires RDMA core type declarations for `ib_qp`, `ib_send_wr`, `ib_recv_wr`, `ib_cq`, `ib_wc`, `ib_device`, `ib_device_attr`, `ib_port_attr`, `ib_ucontext`, `ib_udata`, `vm_area_struct`, `ib_pd`, `ib_cq_init_attr`, `uverbs_attr_bundle`, `ib_qp_attr`, `ib_qp_init_attr`, `ib_srq`, `ib_srq_init_attr`, `ib_srq_attr`, `ib_mr`, `ib_dmah`, and `scatterlist`.
- Refers to `struct ocrdma_qp` for `ocrdma_del_flush_qp`, tying the public-ish verbs header to OCRDMA private QP state.

## Integration Points
- The driver's main file uses these prototypes when filling `ib_device_ops`.
- `ocrdma_verbs.c` provides the definitions, while hardware and main driver files can invoke selected helpers such as `_ocrdma_modify_qp` or `ocrdma_del_flush_qp` for state transitions and flush handling.
- Uverbs-facing prototypes mirror current ib_core callback signatures, making this header a compatibility point when kernel RDMA APIs change.

## Risks
- Signature drift from ib_core callbacks will break provider registration or produce subtle ABI mismatches.
- Exposing `_ocrdma_modify_qp` and `ocrdma_del_flush_qp` in the header means callers outside `ocrdma_verbs.c` can depend on internal state semantics.
- The header has no include guard dependencies of its own beyond the guard; it assumes includers have already brought in the relevant RDMA and private struct declarations.

## Test/Build Signals
- Build with OCRDMA enabled to confirm all prototypes match their definitions and `ib_device_ops` assignments.
- Compile with warnings enabled to catch mismatches in uverbs callback signatures, especially CQ creation and MR registration prototypes.
- Link-time success verifies every declared externally used verb is defined by `ocrdma_verbs.c` or the appropriate companion source.
