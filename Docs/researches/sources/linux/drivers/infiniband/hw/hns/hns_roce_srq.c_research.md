# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_srq.c

## Purpose

`hns_roce_srq.c` implements shared receive queue creation, destruction, async event delivery, SRQ number allocation, SRQC hardware context creation, WQE/index buffer allocation, doorbell setup, and SRQ table initialization for HNS RoCE.

## Important APIs/Data Structures

- `hns_roce_create_srq()` and `hns_roce_destroy_srq()` are the RDMA core SRQ callbacks.
- `hns_roce_srq_event()` delivers hardware SRQ events by looking up the SRQ in an xarray with refcount protection.
- `hns_roce_init_srq_table()` initializes the SRQ xarray and IDA range.
- `struct hns_roce_srq` stores SRQN, WQE count, max SGEs, reserved SGE count, WQE shift, CQ/XRCD IDs, MTRs for WQE and index queues, WRID array, doorbell state, event callback, refcount, completion, mutex, and spinlock.
- `alloc_srq_idx()` and `alloc_srq_wqe_buf()` create MTR-backed index and WQE buffers.
- `alloc_srq_db()` maps user record doorbells or allocates kernel record doorbells when supported.
- `hns_roce_create_srqc()` writes the SRQC image through hardware ops and creates the hardware context.

## Control Flow

Creation initializes locks, validates and rounds SRQ attributes, sets CQ/XRCD fields for extended SRQ types, copies user command data when present, allocates index and WQE buffers, optionally allocates WRID storage for kernel SRQs, maps or allocates record doorbells, allocates an SRQN, gets and stores the SRQC HEM/xarray entry, creates the hardware SRQ context, initializes event/refcount state, and returns SRQN/capability flags to userspace. Failure paths destroy each resource in reverse and increment the SRQ create DFX counter.

Destruction destroys the hardware SRQC, erases the xarray entry, waits for outstanding event references to drop, returns the HEM table entry, frees the SRQN, releases doorbells, destroys WQE/index/WRID buffers, and destroys the mutex.

Async event handling loads the SRQ by masked SRQN, increments the refcount if still alive, translates HNS limit/error events to `IB_EVENT_SRQ_LIMIT_REACHED` or `IB_EVENT_SRQ_ERR`, invokes the registered event handler, and completes teardown when the final reference drops.

## Dependencies

This file depends on RDMA SRQ/uverbs helpers, HNS command mailbox helpers, HEM table get/put, MTR creation from `hns_roce_mr.c`, user/kernel doorbell helpers, xarray, IDA, refcount, completion, bitmap, and hardware callbacks such as `write_srqc()`.

## Integration Points

`hns_roce_main.c` installs SRQ ops only when `HNS_ROCE_CAP_FLAG_SRQ` is set and also installs hardware-specific SRQ ops. QP creation can bind to SRQs, causing QP RQ allocation to be suppressed. Restracker reports SRQ fields and raw SRQC state. XRC SRQs use XRCD IDs allocated by `hns_roce_pd.c`, and SRQs with associated CQs store the target CQN.

## Risks

- SRQ WQE and index buffer sizes must match userspace calculations, especially HIP08 reserved-SGE behavior.
- SRQC xarray insertion occurs before hardware create; failure paths must erase it to avoid bogus async event delivery.
- Refcount/completion handling is critical because async events can race with destroy.
- Record doorbell feature negotiation differs between user and kernel SRQs.
- Attribute rounding updates caller-visible limits; userspace must tolerate rounded depth and SGE values.

## Test/Build Signals

Build should cover SRQ-enabled and SRQ-disabled configurations, plus XRC SRQ support. Runtime tests should create/destroy kernel and user SRQs, validate rounded `max_wr`/`max_sge`, exercise record doorbell paths, inject SRQ limit and catastrophic events, and verify no SRQ xarray/IDA leaks after failed buffer, doorbell, SRQN, or SRQC allocation. RDMA restrack should show SRQN, WQE count, max SGEs, and XRCD for live SRQs.
