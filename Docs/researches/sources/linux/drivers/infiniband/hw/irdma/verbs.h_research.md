# Research: sources/linux/drivers/infiniband/hw/irdma/verbs.h

## Purpose

`verbs.h` defines the irdma private RDMA verbs object model used by `verbs.c`, `utils.c`, and related driver code. It wraps RDMA core objects (`ib_ucontext`, `ib_pd`, `ib_ah`, `ib_mr`, `ib_srq`, `ib_cq`, `ib_qp`) with irdma hardware/shared-code state, queue memory descriptors, user mmap metadata, and helper functions for firmware version and work-completion opcode translation.

## Important APIs/Data Structures

- `struct irdma_ucontext` extends `ib_ucontext` with the owning `irdma_device`, doorbell mmap entry, ABI mode flags, and per-context CQ/QP/SRQ registered memory lists protected by spinlocks.
- `struct irdma_pd` embeds `ib_pd` and `irdma_sc_pd`.
- `struct irdma_av`, `struct irdma_ah`, and `union irdma_sockaddr` represent RoCE address vectors and hardware address handles, including cached parent AH references.
- `struct irdma_hmc_pble`, `struct irdma_cq_mr`, `struct irdma_srq_mr`, `struct irdma_qp_mr`, and `struct irdma_pbl` model queue-memory registration, PBLE allocations, shadows, split CQ memory, and list ownership.
- `struct irdma_mr` wraps `ib_mr` or `ib_mw` and tracks umem, access, registration type, STag, page count/size, saved physical page addresses, and PBLE state.
- `struct irdma_srq`, `struct irdma_cq`, and `struct irdma_qp` hold driver-private queue state, embedded shared-code queue objects, kernel/user memory backing, refcounts, locks, work/timer fields, state flags, and protocol-specific offload information.
- `enum irdma_mmap_flag` and `struct irdma_user_mmap_entry` describe user mmap entries for noncached and write-combined BAR mappings.
- Inline helpers `irdma_fw_major_ver()`, `irdma_fw_minor_ver()`, `set_ib_wc_op_sq()`, `set_ib_wc_op_rq_gen_3()`, and `set_ib_wc_op_rq()` decode firmware versions and translate internal completion opcodes to IB work-completion opcodes.
- Prototypes expose RDMA device lifecycle, multicast MAC generation, QP event delivery, and software-generated completion helpers.

## Control Flow

This header does not implement object lifecycle directly, but its structures encode the control flow used by the implementation. User contexts collect queue memory registrations first; later CQ/QP/SRQ create paths remove matching `irdma_pbl` entries from those lists by user virtual address. QPs reference their send/receive CQs, PD, host context, optional push mmap entries, protocol offload state, CM state, termination timer, and delayed flush work. CQs own resize buffers and generated-completion lists that polling drains. MRs and MWs share a union so memory-window operations can reuse STag/resource handling.

Completion translation helpers are used after the lower-level CQ polling code fills `struct irdma_cq_poll_info`. Send-queue completions are mapped by internal op type. Receive-queue completions use a Gen3-specific path or older opcode/immediate-data rules, with special handling for iWARP's lack of send-with-immediate support.

## Dependencies

- Depends on RDMA core types such as `ib_ucontext`, `ib_pd`, `ib_ah`, `ib_mr`, `ib_mw`, `ib_srq`, `ib_cq`, `ib_qp`, `ib_wc`, `rdma_ah_attr`, `rdma_user_mmap_entry`, and `ib_gid`.
- Depends on irdma shared-code types including `irdma_sc_pd`, `irdma_sc_ah`, `irdma_sc_srq`, `irdma_sc_cq`, `irdma_sc_qp`, `irdma_cq_uk`, `irdma_qp_uk`, `irdma_qp_host_ctx_info`, `irdma_iwarp_offload_info`, `irdma_roce_offload_info`, `irdma_tcp_offload_info`, `irdma_udp_offload_info`, `irdma_pble_alloc`, and `irdma_cq_poll_info`.
- Uses kernel list, spinlock, refcount, completion, waitqueue, timer, workqueue, DMA address, and page types.
- Uses firmware/version masks and internal opcodes defined elsewhere in the driver headers.

## Integration Points

- `verbs.c` uses nearly every structure in this header to implement RDMA core object operations.
- `utils.c` uses `struct irdma_qp`, `struct irdma_cq`, `struct irdma_cmpl_gen`, and helper prototypes for reference management, flush completions, QP events, and device registration.
- Memory registration paths depend on the `irdma_pbl` union fields matching the registration type (`QP`, `CQ`, or `SRQ`).
- Completion polling depends on the inline opcode translators staying consistent with internal UK completion opcodes and RDMA core `ib_wc_opcode` values.
- User mmap behavior depends on `irdma_user_mmap_entry` matching the custom mmap entries inserted during context and push-page setup.

## Risks

- Many structs embed RDMA core objects and are converted by container macros elsewhere; layout changes can break `INIT_RDMA_OBJ_SIZE()` registrations or `to_*` conversions.
- Bitfields in `struct irdma_qp`, `struct irdma_mr`, and `struct irdma_pbl` carry state used across asynchronous paths; changing names or semantics affects flush, teardown, and registration logic.
- The `struct irdma_pbl` union is type-sensitive. Reading the wrong union member after a memory registration type mismatch would corrupt queue setup.
- Completion opcode translation must track hardware/UK opcodes by generation. Missing a new opcode can report `IB_WC_GENERAL_ERR` or wrong receive semantics.
- `struct irdma_qp` is large and contains fields touched by CM, verbs, timers, workqueues, and CQP callbacks; synchronization assumptions are mostly enforced outside the header.

## Test/Build Signals

- Build failures in this header typically surface broadly because it defines core driver object layouts and inline helpers.
- Runtime coverage should include QP/CQ/SRQ/MR object creation, CQ polling across Gen2/Gen3 completion formats, generated flush completions, user mmap setup, and AH caching.
- ABI-sensitive changes require userspace provider compatibility checks because `irdma_ucontext` flags and mmap entries coordinate with uverbs responses.
- No tests live in this header; validation depends on compiling all consumers and running verbs/uverbs workloads.
