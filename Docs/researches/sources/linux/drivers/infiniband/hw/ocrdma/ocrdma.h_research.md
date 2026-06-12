# Research: sources/linux/drivers/infiniband/hw/ocrdma/ocrdma.h

## Purpose
This is the central OCRDMA private header. It defines device capabilities, resource objects, queue state, RDMA object wrappers, conversion helpers, completion helpers, and small hardware utility routines.

## Important APIs and Data Structures
Major structures include `ocrdma_dev_attr`, `ocrdma_dma_mem`, `ocrdma_queue_info`, `ocrdma_eq`, `ocrdma_mq`, `mqe_ctx`, `ocrdma_hw_mr`, `ocrdma_mr`, `ocrdma_pd_resource_mgr`, `ocrdma_dev`, `ocrdma_cq`, `ocrdma_pd`, `ocrdma_ah`, `ocrdma_qp_hwq_info`, `ocrdma_srq`, `ocrdma_qp`, `ocrdma_ucontext`, and `ocrdma_mm`. Inline APIs include `get_ocrdma_*()` container conversions, CQE classifiers, `ocrdma_resolve_dmac()`, `hca_name()`, EQ lookup, ASIC type extraction, priority helpers, link-state helpers, and UDP encapsulation support detection.

## Control Flow
Implementation files embed RDMA core objects in OCRDMA wrappers and use the inline conversion helpers when callbacks receive generic `ib_*` pointers. CQ polling uses CQE validity/type helpers. AH creation uses `ocrdma_resolve_dmac()` to derive destination MACs from multicast/link-local GIDs or supplied RoCE DMAC. Device setup uses attributes, queues, mailbox context, AV table, statistics, and PD resource manager fields declared here.

## Dependencies
The header depends on Linux mutex/list/spinlock/PCI headers, RDMA verbs/user/address headers, shared Emulex `be_roce.h`, and `ocrdma_sli.h` hardware definitions.

## Integration Points
All OCRDMA source files include this header. `ocrdma_ah.c` uses `struct ocrdma_dev`, `struct ocrdma_ah`, `struct ocrdma_pd`, `get_ocrdma_*()` helpers, `ocrdma_resolve_dmac()`, and UDP-encapsulation capability checks from here.

## Risks
This header is a high-blast-radius ABI boundary inside the driver. Struct changes affect hardware command setup, queue layout, ucontext mmap state, and CQ/QP/SRQ synchronization. CQE helper bit interpretation must stay aligned with `ocrdma_sli.h` definitions.

## Test and Build Signals
A full OCRDMA module build is required after changes. Runtime signals include device registration, AH/QP/CQ/MR/SRQ lifecycle, CQ polling correctness, debugfs stats access, and correct DMAC resolution for multicast, link-local, and regular RoCE paths.
