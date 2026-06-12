# Research: sources/linux/drivers/infiniband/hw/hfi1/iowait.h

## Purpose

`iowait.h` declares and mostly implements the reusable HFI1 send-resource wait abstraction. It gives higher-level transmit objects a common way to queue themselves when SDMA/PIO resources are short, track pending work for normal IB and TID RDMA send engines, drain in-flight operations, prioritize waiters, and retrieve queued SDMA transmit requests.

## Important APIs and Data Structures

- `struct iowait_work` contains a work item, a transmit-request list, and a back pointer to the parent `iowait`.
- `struct iowait` contains the wait-list node, sleep/wakeup/drain/priority callbacks, a queue lock pointer, DMA/PIO wait queues, atomic busy counts, queue counters/limits, priority/starvation state, flags, and two `iowait_work` entries.
- Send-engine constants `IOWAIT_SES`, `IOWAIT_IB_SE`, `IOWAIT_TID_SE`, `IOWAIT_PENDING_IB`, and `IOWAIT_PENDING_TID` describe the two supported work legs.
- Inline APIs schedule work, drain or count SDMA/PIO operations, increment/decrement busy counters, wake drain waiters, get queued `sdma_txreq` descriptors, update priority, queue waiters fairly, and map between `iowait` and `iowait_work`.
- Non-inline declarations are implemented in `iowait.c`: flag manipulation, initialization, work cancellation, work flag selection, and top-priority comparison.

## Control Flow

Consumers initialize an embedded `iowait`, then try to transmit. If a send resource is unavailable, they can place the current `sdma_txreq` on an `iowait_work.tx_head`, update counters, and call the configured `sleep` callback to insert the object on a resource wait list. `iowait_queue()` chooses head or tail insertion based on whether packets were already sent, priority, and starvation count.

When resources return, consumers call the configured wakeup path and schedule either the IB or TID work item with `queue_work_on()`. Work handlers pull pending requests with `iowait_get_txhead()`, inspect descriptor counts with `iowait_get_desc()` or `iowait_get_all_desc()`, and update priority from VIP transmit requests. Teardown drains atomics using wait queues and cancels work synchronously.

## Dependencies

The header depends on Linux list, workqueue, waitqueue, scheduler, atomic, and seqlock types. It includes `sdma_txreq.h` for `struct sdma_txreq` and flags such as `SDMA_TXREQ_F_VIP`, while forward-declaring SDMA structures where possible.

## Integration Points

- IPoIB transmit queues embed `struct iowait` for SDMA backpressure.
- Verbs and TID RDMA transmit paths use the two send-engine work entries to separate normal and TID packet construction/retry.
- SDMA completion paths use busy counters and drain wakeups to coordinate teardown and resource return.
- Resource wait-list code uses the stored `seqlock_t *lock` to know which queue lock protects the `list` entry.

## Risks

- Most functions are inline and manipulate shared list/atomic state; callers must hold the appropriate queue locks around list operations.
- `iowait_pio_drain()` uses a one-second timeout instead of an unbounded wait, so callers must tolerate residual PIO busy state.
- Descriptor-count and priority helpers inspect only the first queued request per send engine and increment priority for VIP packets; repeated calls can change priority unless the caller resets it through `iowait_init_priority()`.
- Queue fairness relies on callers accurately passing `pkts_sent`; wrong values can increase starvation or reorder waiters unexpectedly.
- `tx_count`, `count`, and queue contents must be updated consistently by consumers because this header only increments some counters and does not enforce limits itself.

## Test and Build Signals

- Build coverage should catch SDMA transmit request layout and flag changes, callback signature drift, and workqueue API changes.
- Unit-style tests in consumer code should verify wait-list insertion order, IB/TID work scheduling, busy counter drain/wakeup, VIP priority updates, and request removal from `tx_head`.
- Runtime stress should include SDMA descriptor exhaustion, PIO credit exhaustion, teardown while work is pending, and mixed normal/TID RDMA traffic.
