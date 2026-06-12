# Research: sources/linux/drivers/crypto/ccree/cc_request_mgr.c

## Purpose
This file owns submission, queue accounting, backlog handling, synchronous wait support, and interrupt-driven completion processing for CryptoCell hardware requests. It is the driver’s serialization and liveness layer between descriptor producers and the device queue.

## Important APIs/Data Structures
- `struct cc_req_mgr_handle`: central manager state containing hardware queue capacity, software FIFO indices, free-slot tracking, completion bookkeeping, a dummy completion descriptor, and backlog/tasklet resources.
- `struct cc_bl_item`: backlog node carrying a copied request descriptor sequence and notification state.
- Public APIs:
  - `cc_req_mgr_init`
  - `cc_req_mgr_fini`
  - `cc_send_request`
  - `cc_send_sync_request`
  - `send_request_init`
  - `complete_request`
- Internal helpers:
  - `cc_queues_status`
  - `cc_do_send_request`
  - `cc_enqueue_backlog`
  - `cc_proc_backlog`
  - `proc_completions`
  - `comp_handler`
  - `cc_axi_comp_count`

## Control Flow
- Initialization allocates `cc_req_mgr_handle`, sets up the lock/tasklet or workqueue, reads queue size from hardware, allocates a coherent word for the dummy completion writeback, and builds a one-descriptor completion sequence.
- Normal async submission enters `cc_send_request`: acquire a runtime PM reference, lock the hardware queue, check software and hardware capacity, optionally move the request into the backlog if the caller allowed it, otherwise write descriptors immediately and return `-EINPROGRESS`.
- Sync submission uses `cc_send_sync_request`: attach a local completion callback, wait for enough queue space for the descriptor sequence plus the dummy completion descriptor, enqueue both, then block until the callback fires.
- `send_request_init` is a special init-time fast path that assumes it is not racing with other flows and directly marks the last descriptor as queue-terminating before enqueuing.
- Interrupt handling starts from `complete_request`, which wakes waiters and schedules deferred completion work. `comp_handler` clears masked interrupt bits, refreshes AXI completion counters, drains completed requests through `proc_completions`, unmasks completion interrupts again, and then tries to flush the backlog.
- `proc_completions` dequeues software FIFO entries in completion order, decodes CPP abort bits into an error code when applicable, invokes the user callback, advances the tail, and releases the runtime PM reference.

## Dependencies
- `cc_driver.h` for `cc_drvdata`, queue size constants, register access, interrupt masks, and per-request metadata types.
- `cc_hw_queue_defs.h` via the public header for descriptor building helpers.
- `cc_host_regs.h` / `cc_kernel_regs.h` indirectly for completion and queue register constants.
- `cc_pm.h` for runtime PM acquisition/release around active requests.
- Linux tasklet or workqueue infrastructure, spinlocks, DMA coherent allocation, completions, and `array_index_nospec`.

## Integration Points
- All hardware-using ccree engines, including `cc_hash.c`, submit through this manager.
- Runtime PM is coupled directly to queue occupancy: each queued request holds a PM reference until completion processing returns it.
- CPP error handling depends on slot-specific abort bits defined in `cc_host_regs.h`.
- Probe/init code outside this subset must call `cc_req_mgr_init` before any request submission and `complete_request` from the top-half IRQ handler.

## Risks
- Queue accounting is delicate. `q_free_slots` is maintained partly from reads and partly by subtracting submitted sequence lengths; any mismatch can wedge submission or overrun the hardware FIFO.
- Backlog entries copy full descriptor sequences. If future users exceed `CC_MAX_DESC_SEQ_LEN`, backlog copies truncate conceptually even though callers may still build longer sequences elsewhere.
- `cc_send_sync_request` waits on `hw_queue_avail` in a loop; lost wakeups or completion-accounting bugs can deadlock synchronous operations.
- Completion processing assumes in-order correspondence between AXI completions and the software request FIFO. Any hardware or submission-path deviation from that assumption breaks callback delivery.

## Test/Build Signals
- Build-time signal comes from broad linkage: this manager is referenced by multiple ccree engines.
- Runtime coverage should include async, sync, backlog-enabled, and queue-full scenarios, plus suspend/resume because active requests pin runtime PM.
- Useful stress tests are high-concurrency small requests, forced backlog, and fault injection for CPP abort bits and DMA allocation failures.
