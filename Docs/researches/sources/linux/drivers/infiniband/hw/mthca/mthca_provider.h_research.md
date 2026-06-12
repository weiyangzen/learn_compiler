# Research: sources/linux/drivers/infiniband/hw/mthca/mthca_provider.h

## Purpose
This header defines MTHCA's RDMA core object wrappers and shared provider-side state. It is the common type contract for resource implementation files and provider callbacks.

## Important APIs and Data Structures
The header defines access flag bits, buffer descriptors, `struct mthca_uar`, `struct mthca_ucontext`, `struct mthca_mr`, `struct mthca_pd`, `struct mthca_eq`, `struct mthca_ah`, `struct mthca_cq`, `struct mthca_srq`, `struct mthca_wq`, `struct mthca_sqp`, and `struct mthca_qp`. Inline `to_m*()` helpers convert RDMA core objects to MTHCA containers.

## Control Flow
The header itself has no runtime flow, but its documented locking model governs CQ/QP event, completion, and destroy paths. Table locks protect lookups and refcounts; per-object locks protect object mutation; destroy removes the table pointer, drops the table reference, and waits for asynchronous users.

## Dependencies
It includes RDMA verbs and packing headers and is included by provider, QP, SRQ, CQ, AH, MR, PD, and EQ implementation files.

## Integration Points
RDMA core allocation uses `INIT_RDMA_OBJ_SIZE()` in `mthca_provider.c` to allocate these wrappers. QP/SRQ code uses work queue layout fields, mem-free DB pointers, wait queues, and object refcounts defined here.

## Risks
Changing struct layouts affects every file that embeds RDMA core objects. Locking-order documentation is part of the correctness contract; violating CQ-before-QP/table-before-object ordering risks deadlocks or use-after-free during completions and async events.

## Test and Build Signals
Header changes should trigger a full MTHCA build. Runtime signals include stable CQ/QP destroy under concurrent completions/events, correct object container conversions, and no lockdep complaints on CQ/QP/SRQ paths.
