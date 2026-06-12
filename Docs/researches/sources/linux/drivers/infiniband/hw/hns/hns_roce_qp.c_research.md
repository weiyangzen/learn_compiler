# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_qp.c

## Purpose

`hns_roce_qp.c` implements HNS queue-pair creation, destruction, modification, event delivery, flush handling, QPN allocation, WQE/SGE buffer layout, doorbell setup, and QP table lifetime management. It is the central resource-management file for HNS send/receive work queues.

## Important APIs/Data Structures

- Public RDMA callbacks include `hns_roce_create_qp()`, `hns_roce_modify_qp()`, and helper destroy path `hns_roce_qp_destroy()`.
- Event paths include `hns_roce_qp_event()`, `hns_roce_flush_cqe()`, `flush_cqe()`, and the deferred `flush_work_handle()`.
- `hns_roce_init_qp_table()` / `hns_roce_cleanup_qp_table()` initialize banked QPN IDAs, xarrays, and flow-control mutexes.
- `struct hns_roce_qp` contains embedded `ib_qp`, QPN, state, SQ/RQ work queues, extended SGE region, MTR buffer, doorbell records, congestion type, event callback, refcount, completion, and list nodes for device/CQ tracking.
- Bank helpers (`select_qp_bankid()`, `alloc_qpn_with_bankid()`, `free_qpn()`) spread QPNs across hardware banks and preserve affinity to CQ banks.
- Buffer helpers (`set_rq_size()`, `set_user_sq_size()`, `set_kernel_sq_size()`, `set_ext_sge_param()`, `set_wqe_buf_attr()`, `alloc_qp_buf()`) compute queue depths, strides, inline data, and MTR regions.
- Doorbell helpers manage user/kernel record doorbells and direct-WQE mmap entries.

## Control Flow

QP creation validates type support, records XRC or GSI-specific fields, initializes locks and flush work, rejects unsupported create flags, derives SQ/RQ sizes from kernel or user attributes, allocates kernel WRID arrays when needed, creates the WQE MTR, allocates a QPN, maps doorbells and optional direct-WQE mmap entries, allocates QPC/IRRL/TRRL/SCCC HEM entries, stores the QP in the xarray and CQ/device lists, copies user response data, initializes optional flow control, and finally sets the public QP number plus event/refcount state. Error labels unwind in reverse.

QP destruction waits for references and deferred flush work to drain, then frees QPC resources, QPN, MTR buffer, WRID arrays, doorbells/mmap entries, and mutex state. `hns_roce_qp_remove()` removes the QP from the xarray and linked lists under caller-held locks.

Modification locks the QP mutex, verifies current state if requested, handles userspace transition to error by reading record-doorbell heads, uses `ib_modify_qp_is_ok()`, validates port/pkey/atomic/MTU attributes, delegates hardware programming to `hr_dev->hw->modify_qp()`, and optionally copies traffic-class response data to userspace. Failures increment the QP modify DFX counter.

Async events look up QPs in the xarray with refcount protection, translate HNS event types to RDMA `ib_event` values, and invoke the consumer handler. HIP08 flush work moves a QP to error state asynchronously because mailbox operations may sleep.

## Dependencies

This file depends on RDMA core state validation, user-data ABI helpers, umem-backed MTR allocation from `hns_roce_mr.c`, HEM table get/put helpers, HNS doorbell helpers, CQ locking/list structures, netdev MTU conversion, xarray/refcount/completion primitives, and hardware callbacks such as `modify_qp()` and `qp_flow_control_init()`.

## Integration Points

The create/modify callbacks are installed in `hns_roce_main.c`. CQ code consumes QP list nodes, WQE accessors, overflow checks, and flush state. MR/MTR code backs QP buffers. Restracker reports QP queue sizes and raw QPC/SCCC contexts. Device error handling in `hns_roce_main.c` walks `hr_dev->qp_list` to notify armed CQs with pending QP work. SRQ and XRC behavior affects whether RQ/SQ resources are allocated.

## Risks

- QPN bank accounting must stay balanced across all error and destroy paths.
- CQ locking uses ordered locking to avoid deadlocks when send and receive CQs differ; callers must respect the locking contract.
- Userspace error flushing depends on record doorbells being present; otherwise flush CQE is explicitly unsupported.
- Direct-WQE mmap lifetime is tied to QP creation failure and destroy paths.
- Queue sizing involves power-of-two rounding, SGE reservation on HIP08, inline-data expansion, and bank-limit feature flags; off-by-one errors can expose invalid WQE layouts.
- The local source snapshot showed duplicated code fragments in this file during inspection, so a real build is needed to distinguish corpus artifacts from compile-breaking duplication.

## Test/Build Signals

Build should cover RC, UD, GSI, XRC_INI, XRC_TGT, user and kernel QPs, HIP08/HIP09 feature gates, direct WQE, record doorbells, and QP flow control. Runtime tests should create/modify/destroy QPs across state transitions, validate send/receive limits returned to callers, exercise error-state flushing with pending CQEs, confirm QPN reuse/bank counts after failures, and run lockdep with shared and distinct send/receive CQs. DFX QP create/modify counters should remain stable in successful flows.
