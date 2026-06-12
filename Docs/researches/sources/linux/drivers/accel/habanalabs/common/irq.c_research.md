# Research: sources/linux/drivers/accel/habanalabs/common/irq.c

## Purpose
This file implements interrupt-side completion, event-queue, and user-interrupt handling for the common Habanalabs driver. It translates CQ/EQ entries into queued work, advances queue accounting, completes user waits/timestamp registrations, and initializes/resets CQ and EQ ring buffers.

## Important APIs and data structures
`struct hl_eqe_work` packages an EQ entry for deferred processing on `hdev->eq_wq`.

`hl_irq_handler_cq` consumes completion queue entries, decides whether completion is per-CS or per-job, schedules finish work, clears ready bits, and returns CQ slots.

`job_finish` and `cs_finish` bridge from interrupt context to workqueue context using `job->finish_work` and `cs->finish_work`, while also updating queue `ci`.

The user-interrupt side is split between `handle_user_interrupt_wait_list`, `handle_user_interrupt_ts_list`, and `handle_registration_node`, which manage completion objects, timestamp buffer writes, and deferred release of referenced buffers/CBs through `hl_ts_free_objects`.

`hl_irq_handler_eq` consumes event queue entries, verifies EQ index sequencing, defers EQ entry handling to `asic_funcs->handle_eqe`, clears entries, and updates device EQ consumer index.

Lifecycle helpers `hl_cq_init`, `hl_cq_fini`, `hl_cq_reset`, `hl_eq_init`, `hl_eq_fini`, `hl_eq_reset`, and `hl_eq_dump` manage queue memory and reset visibility.

## Control flow
On a completion interrupt, `hl_irq_handler_cq` loops over ready CQ entries until it finds one without `CQ_ENTRY_READY`. For each entry it performs a DMA read barrier, decodes the shadow index, chooses between `cs_finish` and `job_finish` based on `asic_prop.completion_mode`, clears the ready bit, increments `cq->ci`, and increments `free_slots_cnt`.

`job_finish` looks up the job from the queue shadow array using the CQ shadow index, stamps the completion timestamp, queues `finish_work`, and increments the queue consumer index. `cs_finish` resolves the CS from `shadow_cs_queue`, increments all participating queues’ consumers, stamps the CS completion time, and queues CS completion work.

User interrupt handling is split by interrupt type. For CQ-like user interrupts, `hl_irq_user_interrupt_handler` first completes waiters on both common and per-interrupt wait lists, then processes timestamp registration lists. Timestamp handling may need to release mmap buffers and CBs, so `handle_registration_node` only builds free-job lists in IRQ context and `hl_ts_free_objects` performs the actual `hl_mmap_mem_buf_put` and `hl_cb_put` work later on a dedicated workqueue.

EQ interrupts run through `hl_irq_handler_eq`, which validates ready/index bits, optionally warns if EQ events arrive while disabled, copies each EQ entry into a heap work item, queues that work to `eq_wq`, clears the ready bit, advances `eq->ci`, and informs the device of the new consumer index.

Threaded interrupt handlers are used for TPC asserts, unexpected user interrupts, and EQ error interrupts, each of which escalates into reset/error-handling flows.

## Dependencies
This file depends on the queue scheduler’s `shadow_queue` and `shadow_cs_queue`, on workqueues owned by `struct hl_device`, on buffer/CB refcount helpers (`hl_mmap_mem_buf_put`, `hl_cb_put`), and on `hdev->asic_funcs` for EQ event processing and EQ CI updates.

It also depends on common interrupt registration structures like `struct hl_user_interrupt`, `struct hl_user_pending_interrupt`, completion objects, and timestamp bookkeeping structs defined elsewhere in the driver.

## Integration points
This file is the runtime counterpart to `hw_queue.c`. Submission code stores jobs/CSes into shadow structures; this interrupt code retrieves them and completes them.

It also integrates with memory/timestamp infrastructure by writing timestamps into mapped buffers and releasing their associated mmap buffer references when interrupt conditions are satisfied.

Reset/error handling integrates with the broader device recovery flow via `hl_device_cond_reset`.

## Risks
The CQ and EQ handlers are performance- and ordering-sensitive. Missing the ready-bit protocol, barriers, or consumer-index updates would lead to repeated completions, dropped completions, or stale entries being reprocessed after reset.

The timestamp-registration path is particularly delicate because it manipulates shared wait lists under spinlocks, writes directly into user-mapped timestamp storage, and defers object releases across contexts.

`cs_finish` and `job_finish` both trust shadow arrays populated earlier. Any mismatch between submission-time indexing and completion-time decoding will cause wrong completions or null dereferences.

## Test and build signals
Build signals include exported queue lifecycle helpers and several IRQ handler entry points that other driver code must register correctly.

Runtime signals include warnings for missing CS pointers in the shadow array, EQ index mismatches, interrupts arriving while the device is disabled, and explicit error logs for TPC/unexpected/EQ-error paths.

Validation should cover completion-mode differences, timestamp registration completion, EQ event delivery ordering, and queue reset ensuring old entries are cleared.
