# Research: sources/linux/drivers/infiniband/hw/hfi1/verbs_txreq.c

## Purpose

`verbs_txreq.c` manages allocation and release of `struct verbs_txreq` objects used by the kernel verbs transmit path. It provides a per-device slab cache, handles MR reference release and SDMA descriptor cleanup, and wakes QPs sleeping because no transmit request memory was available.

## Important APIs/Data Structures

- `hfi1_put_txreq(struct verbs_txreq *tx)` releases one transmit request and may wake a waiter from `dev->txwait`.
- `__get_txreq(struct hfi1_ibdev *dev, struct rvt_qp *qp)` allocates a transmit request or queues the QP on `txwait`; it requires `qp->s_lock`.
- `verbs_txreq_init(struct hfi1_ibdev *dev)` creates a per-unit kmem cache.
- `verbs_txreq_exit(struct hfi1_ibdev *dev)` destroys that cache.
- The code uses `struct hfi1_ibdev::txwait_lock`, `txwait`, `n_txwait`, `verbs_txreq_cache`, and `struct hfi1_qp_priv::s_iowait`.

## Control Flow

`__get_txreq()` takes the device transmit-wait seqlock and first verifies that the QP is still in a receive/processable state. It tries to allocate from the slab cache with `VERBS_TXREQ_GFP`. On success it returns the object. On allocation failure, it queues the QP's `s_iowait` on `dev->txwait` if not already queued, sets `RVT_S_WAIT_TX`, clears `RVT_S_BUSY`, traces the sleep, and takes a QP reference for the later wakeup.

`hfi1_put_txreq()` releases any MR reference, calls `sdma_txclean()` to clean the embedded SDMA request, frees the object to the slab cache, then checks the wait list. If a waiter exists, it removes the first one under the seqlock, clears the list link, and calls `hfi1_qp_wakeup()` with `RVT_S_WAIT_TX`.

Initialization and exit simply create and destroy the slab cache named by HFI unit number.

## Dependencies

The file includes `hfi.h`, `verbs_txreq.h`, `qp.h`, and `trace.h`. It depends on RDMAVT QP state flags, `rvt_put_mr()`, SDMA cleanup, HFI1 QP wakeup logic, seqlock/list APIs, slab cache APIs, and tracepoints from `trace_tx.h`.

## Integration Points

Transport make-request functions obtain transmit requests through the `get_txreq()` wrapper around `__get_txreq()`. DMA and PIO send paths eventually call `hfi1_put_txreq()` directly or from completion callbacks. `verbs.c` creates/destroys the cache during IB device registration/unregistration. The wait list integrates with QP send scheduling by waking QPs once memory is returned.

## Risks

Correct lock use is essential: allocation wait-list manipulation is protected by `txwait_lock`, while callers must hold QP send lock for `__get_txreq()`. QP references taken when sleeping must be matched by wakeup handling outside this file. Failing to call `sdma_txclean()` or `rvt_put_mr()` would leak DMA/MR resources. Waking only one waiter per free is intentional but can affect fairness under memory pressure.

## Test/Build Signals

Runtime signals include successful send under normal allocation, forced slab allocation failures that put QPs on `RVT_S_WAIT_TX`, wakeup when a txreq is freed, clean teardown with empty `txwait`, and no MR/DMA leaks. Build signals are successful integration with `verbs_txreq.h`, `verbs.h`, and current SDMA/RDMAVT APIs.
