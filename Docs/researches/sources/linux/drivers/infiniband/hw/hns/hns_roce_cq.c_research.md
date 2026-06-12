# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_cq.c

## Purpose
This file implements completion queue creation, destruction, event delivery, and CQ table initialization for HNS RoCE. It connects RDMA core CQ objects to hardware CQC contexts, MTR-backed CQE memory, doorbell records, and interrupt lookup.

## Important APIs/Data Structures
- `hns_roce_create_cq()` validates attributes, copies userspace input, allocates CQ buffer, doorbell, CQN, and CQC, then returns userspace response data.
- `hns_roce_destroy_cq()` tears those resources down in reverse order.
- `hns_roce_cq_completion()` dispatches completion callbacks from CEQ events.
- `hns_roce_cq_event()` dispatches async CQ error events with refcount protection.
- `hns_roce_init_cq_table()` and `hns_roce_cleanup_cq_table()` initialize banks, IDAs, xarray, and bank masks.
- CQ bank helpers distribute CQN allocation across banks and, for HIP09+, across user contexts.

## Control Flow
Creation rejects unsupported flags, validates CQE count/vector, and optionally reads `hns_roce_ib_create_cq` from userspace. It rounds CQ depth to a power of two, selects CQE size, creates an MTR for CQE storage, maps or allocates record doorbells when supported, allocates a banked CQN, stores the CQ in the xarray, writes a CQC mailbox buffer through `hr_dev->hw->write_cqc()`, and sends `HNS_ROCE_CMD_CREATE_CQC`. Destruction sends `DESTROY_CQC`, removes the xarray entry, synchronizes the IRQ, waits for event refcounts, and releases HEM, CQN, doorbell, and MTR resources.

## Dependencies
The file depends on RDMA uverbs/umem APIs, HNS command helpers, HEM table helpers, MTR helpers declared in `hns_roce_device.h`, and common register definitions. Hardware callbacks provide CQC encoding. Doorbell mapping uses `hns_roce_db_map_user()` and `hns_roce_alloc_db()`.

## Integration Points
CQ objects are published in `hr_dev->cq_table.array` for event interrupt lookup. Hardware CQC creation uses the command layer and HEM table allocation. QP/SRQ paths attach to CQ `sq_list`/`rq_list` and use CQ doorbells and completion callbacks.

## Risks
Resource unwind is multi-stage; missing a reverse cleanup can leak MTRs, CQN IDs, DB pages, or HEM entries. Event delivery races with destruction, so the xarray lock, IRQ synchronization, refcount, and completion must remain consistent. Userspace ABI compatibility depends on `udata` size checks for CQE size and cap flags.

## Test/Build Signals
Build signals include matching uverbs ABI structures and MTR/command prototypes. Runtime tests should cover kernel and userspace CQ creation, invalid CQE/vector rejection, CQE size selection, HIP09 bank distribution, completion callback delivery, async CQ error events, and teardown while interrupts are active.
