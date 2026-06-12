# Research: sources/linux/drivers/infiniband/sw/siw/siw_cq.c

## Purpose
`siw_cq.c` translates SIW completion queue entries into RDMA core `struct ib_wc` work completions and provides CQ flushing. It is the low-level CQ consumer path used by polling and destroy/flush operations.

## Important APIs/Data Structures
- `map_wc_opcode[]` maps internal `enum siw_opcode` values to `enum ib_wc_opcode`.
- `map_cqe_status[]` maps internal SIW work-completion statuses to RDMA core `enum ib_wc_status`.
- `siw_reap_cqe()` reads one valid CQE under the CQ lock, fills an `ib_wc`, clears the CQE valid flag, and advances `cq_get`.
- `siw_cq_flush()` repeatedly reaps CQEs until none remain.

## Control Flow
`siw_reap_cqe()` locks the CQ, checks the slot at `cq_get % num_cqe`, and only proceeds if `SIW_WQE_VALID` is set. For kernel CQs it copies QP pointer, opcode, status, byte count, work request ID, and optional remote invalidation data. For user-mapped CQs it defensively bounds-checks opcode and status before indexing the mapping arrays because userspace can modify the mmapped CQE array. The CQE is invalidated with `WRITE_ONCE()`, `cq_get` advances, and the function returns one completion; otherwise it returns zero.

## Dependencies
This file depends on `rdma/ib_verbs.h`, SIW ABI CQE fields from `siw.h`, RDMA resource classification via `rdma_is_kernel_res()`, and the CQ lock/queue layout allocated in `siw_verbs.c`.

## Integration Points
`siw_verbs.c` calls `siw_reap_cqe()` from `siw_poll_cq()` and flushes CQs on destroy. `siw_qp.c` produces CQEs through `siw_sqe_complete()` and `siw_rqe_complete()` using the same flags and indices. User-space CQ mmap behavior depends on the same CQE layout and notification control area.

## Risks
Mapping arrays must stay in sync with the SIW opcode/status enums. User-mapped CQEs require bounds checks before array indexing; missing checks would make userspace able to trigger out-of-bounds reads. CQ flush discards completion contents, so it must only be used when teardown or forced draining makes that acceptable. Producer/consumer correctness relies on valid flag ordering between QP completion producers and this consumer.

## Test/Build Signals
Build signals include enum coverage for `SIW_NUM_OPCODES` and `SIW_NUM_WC_STATUS`. Runtime signals include correct poll counts, correct `IB_WC_WITH_INVALIDATE` propagation for kernel clients, safe polling of user-mapped CQs with corrupted opcode/status fields, CQ empty behavior, and no CQ lock contention deadlocks during destroy flush.
