# Research: sources/linux/drivers/infiniband/hw/hfi1/iowait.c

## Purpose

`iowait.c` implements the non-inline portions of the HFI1 I/O wait helper used by QP/PQ-like objects that need to pause and resume transmission when SDMA descriptors, PIO credits, or related send resources are unavailable. It initializes wait state, tracks flags, cancels queued work, identifies pending send-engine work, and helps choose priority among waiters.

## Important APIs and Data Structures

- `struct iowait` and `struct iowait_work` are defined in `iowait.h`; this file initializes and manipulates them.
- `iowait_set_flag()`, `iowait_flag_set()`, and `iowait_clear_flag()` wrap bit operations with `trace_iowait` tracepoints.
- `iowait_init()` initializes wait queues, atomics, callbacks, list heads, work items for the IB and TID send engines, counters, and flags.
- `iowait_cancel_work()` synchronously cancels IB and optional TID work items.
- `iowait_set_work_flag()` maps an `iowait_work` pointer to `IOWAIT_PENDING_IB` or `IOWAIT_PENDING_TID`.
- `iowait_priority_update_top()` compares priority plus starvation count to select the highest-priority waiter.

## Control Flow

Callers embed `struct iowait` in a higher-level send object, then call `iowait_init()` with work callbacks and resource-shortage callbacks. The function creates two send-engine work slots: one for normal IB work and one for TID RDMA work. Later, resource queues can set/clear flags, schedule work through inline helpers in `iowait.h`, and cancel pending work during teardown.

Priority comparison shifts `priority` by four bits and adds `starved_cnt`, so priority dominates but starvation can influence ordering within nearby priority levels. Work flag selection distinguishes the default IB send engine from the TID send engine by pointer identity.

## Dependencies

This file includes `iowait.h` and `trace_iowait.h`. It depends on Linux workqueue, waitqueue, list, atomic, and bitops facilities through the header. Its callback types depend on HFI1 SDMA structures (`sdma_engine`, `sdma_txreq`) but the implementation only stores or compares those callbacks and work objects.

## Integration Points

- Verbs, TID RDMA, user SDMA, or IPoIB send queues can embed `struct iowait` to share backpressure behavior.
- `ipoib.h` embeds `struct iowait` in each `hfi1_ipoib_txq`.
- Tracepoints provide visibility for flag transitions.
- SDMA/PIO wakeup paths call the callbacks and inline helpers defined in `iowait.h`, while this file provides initialization/cancellation support.

## Risks

- `iowait_cancel_work()` only cancels TID work if the work function is set; callers must initialize consistently before cancellation.
- Work flag selection assumes the input pointer belongs to the parent `iowait`'s `wait[]` array; invalid pointers will be classified as TID work.
- Priority and starvation fields are `u8`, so repeated priority/starvation changes can wrap if callers do not bound behavior.
- Callback contracts state that sleep/wakeup callbacks may run with locks held and must not actually sleep or submit txreqs directly in unsafe lock contexts.

## Test and Build Signals

- Compile coverage should catch callback signature drift between `iowait.c`, `iowait.h`, SDMA code, and consumers.
- Runtime signals include trace events on flag set/clear, successful queue scheduling/cancellation, and correct wakeup after SDMA/PIO drain.
- Backpressure tests should cover both IB and TID send-engine work, priority selection under starvation, and teardown with queued work.
