# Research: sources/linux/drivers/infiniband/sw/rdmavt/cq.c

## Purpose
This file implements rdmavt completion queues, including queue allocation, completion insertion, notification, polling, resizing, user mmap support, and completion callback workqueue management.

## Important APIs/Data Structures
Public functions are `rvt_cq_enter()`, `rvt_create_cq()`, `rvt_destroy_cq()`, `rvt_req_notify_cq()`, `rvt_resize_cq()`, `rvt_poll_cq()`, `rvt_driver_cq_init()`, and `rvt_cq_exit()`. It uses `struct rvt_cq`, user queue `struct rvt_cq_wc`, kernel queue `struct rvt_k_cq_wc`, `struct ib_wc`, `struct ib_uverbs_wc`, and `comp_vector_wq`.

## Control Flow
Create validates flags and entry count, allocates a vmalloc-backed user or kernel queue with one extra slot, creates mmap info for user queues, reserves a CQ count, initializes locks/work, and chooses a completion CPU. `rvt_cq_enter()` checks head/tail sanity, detects full queues, writes a WC into user or kernel storage, updates head, and queues completion work if notification is armed. Poll consumes kernel queue entries by advancing tail. Resize allocates a new queue, copies existing entries in order, swaps queues under lock, updates mmap info for user queues, and frees old storage. Destroy flushes callback work, decrements count, and releases queue/mmap references.

## Dependencies
It depends on vmalloc, RDMA uverbs atomic accessors, rdmavt mmap helpers, tracing, workqueues, and low-level completion-vector CPU callbacks.

## Integration Points
Queue producers in rdmavt QP/RC/SRQ paths call `rvt_cq_enter()`. User CQs integrate with `rvt_mmap()`. RDMA core calls create/destroy/resize/poll/notify callbacks.

## Risks
User-visible head/tail values can be corrupted, so the code clamps them but still must guard full/invalid states. Notification work can race with destroy, hence `flush_work()`. Resize must not shrink below pending entries.

## Test/Build Signals
Signals include CQ create/destroy for user and kernel clients, completion insertion and polling, notification callbacks, missed-event reporting, resize with pending entries, and clean workqueue init/exit.
