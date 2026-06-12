# Research: sources/linux/drivers/infiniband/hw/irdma/user.h

## Purpose
`user.h` defines the user/kernel shared RDMA operation model for the IRDMA driver. It provides public constants, async-event identifiers, completion statuses, queue and work-request data structures, user-kernel queue initialization structures, WQE operation callbacks, and prototypes implemented by `uk.c`.

## Important APIs and Data Structures
Key constants include access flags, operation types (`IRDMA_OP_TYPE_*`), async event codes (`IRDMA_AE_*`), hardware capacity constants, and completion notification/status enums. `struct irdma_ring`, `struct irdma_cqe`, `struct irdma_extended_cqe`, and `struct irdma_qp_quanta` model queue memory.

Posting structures include `struct irdma_post_sq_info`, `struct irdma_post_send`, `struct irdma_rdma_write`, `struct irdma_rdma_read`, `struct irdma_bind_window`, atomic operation structs, and `struct irdma_post_rq_info`. Runtime queue objects are `struct irdma_qp_uk`, `struct irdma_cq_uk`, and `struct irdma_srq_uk`. Completion output is `struct irdma_cq_poll_info`. `struct irdma_wqe_uk_ops` abstracts hardware-generation-specific fragment, inline data, and memory-window WQE formatting.

The declared APIs include send-side operations (`irdma_uk_rdma_write`, `irdma_uk_rdma_read`, `irdma_uk_send`, inline variants, atomics, invalidate, NOP), receive posting (`irdma_uk_post_receive`, `irdma_uk_srq_post_receive`), CQ operations (`irdma_uk_cq_poll_cmpl`, request notification, init/resize/clean), QP/SRQ initialization, and WQ depth/shift calculators.

## Control Flow
Callers initialize `irdma_qp_uk`, `irdma_cq_uk`, or `irdma_srq_uk` with init-info structs, then use post APIs to claim ring entries and write WQEs. Completions are consumed through `irdma_uk_cq_poll_cmpl`, which returns `struct irdma_cq_poll_info` and advances SQ/RQ/CQ rings. The inline helper `irdma_ae_to_qp_err_code` maps async event ids to flush codes and QP event classes used by completion error handling.

## Dependencies
The header depends on InfiniBand scatter-gather types (`struct ib_sge`), Linux integer and bitfield conventions, IRDMA hardware constants from included lower-level headers, and queue macros used by the implementation. It is included by `type.h`, `uk.c`, and broader driver files that need shared queue semantics.

## Integration Points
`uk.c` is the primary implementation of this API. `type.h` embeds `irdma_qp_uk`, `irdma_cq_uk`, and `irdma_srq_uk` in full software-context objects. Higher-level verbs and hardware-control paths build `irdma_post_sq_info`/`irdma_post_rq_info` values and rely on these shared queue routines for descriptor formatting.

## Risks
This header defines many hardware-facing constants and packed semantics without type safety, so mismatched operation type, SGE count, inline length, or hardware revision can create invalid descriptors. Ring and polarity fields are shared mutable state; callers need correct serialization. Async event mapping in `irdma_ae_to_qp_err_code` is policy-sensitive and must stay aligned with hardware/FW event definitions and upper-layer error expectations.

## Test/Build Signals
Compile coverage should include both kernel and user-facing code paths that consume the shared ABI-like structures. Runtime validation should exercise all post operations, CQ polling for SQ/RQ/SRQ, flush error mapping, Gen1 versus newer WQE operation callbacks, inline data limits, fragment-count limits, and queue depth calculations at min/max hardware boundaries.
