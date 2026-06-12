# Research: sources/linux/drivers/s390/block/dasd.c

## Purpose
This file is the common core for S/390 DASD block devices. It manages DASD device/block lifecycles, state transitions, CCW request allocation and execution, interrupt completion, error recovery handoff, blk-mq integration, debug/profiling infrastructure, path events, autoquiesce, and generic helpers used by DASD disciplines such as ECKD, FBA, and DIAG.

## Important APIs/Data Structures
- Exported globals include `dasd_debug_area` and `dasd_diag_discipline_pointer`.
- `struct dasd_device` and `struct dasd_block` are allocated by `dasd_alloc_device()` and `dasd_alloc_block()` and carry queues, timers, tasklets, state, debugfs/profile state, memory pools, and block-layer state.
- `struct dasd_ccw_req` is the central channel-command request object; allocation helpers include `dasd_smalloc_request()` for normal chunks and `dasd_fmalloc_request()` for ESE format chunks.
- `dasd_mq_ops` provides blk-mq callbacks: `queue_rq`, `complete`, `timeout`, `init_hctx`, and `exit_hctx`.
- `dasd_device_operations` provides block-device open/release/ioctl/getgeo/set_read_only integration.
- Discipline callbacks drive hardware-specific behavior: `check_device`, `build_cp`, `free_cp`, `start_IO`, `term_IO`, `erp_action`, `erp_postaction`, `do_analysis`, path-event handlers, geometry, and sense dumping.

## Control Flow
Device state is target-driven: `dasd_set_target_state()` moves through `NEW`, `KNOWN`, `BASIC`, `READY`, `ONLINE`, and `UNFMT` by calling `dasd_increase_state()` or `dasd_decrease_state()`. Entering BASIC creates debugfs/profile/host entries and gendisk state; entering READY runs discipline analysis, queue-limit setup, capacity setting, and partition scanning; entering ONLINE schedules the block bottom half.

I/O begins in `do_dasd_request()`, which validates readiness, stopped/read-only/failfast state, asks the discipline to build a CCW program, starts the blk-mq request, attaches the CQR to the block queue, records profiling, and schedules the block tasklet. `dasd_block_tasklet()` processes completed/error CQRs, invokes ERP where needed, completes or requeues blk-mq requests via `__dasd_cleanup_cqr()`, and pushes filled CQRs to the device queue. `dasd_device_tasklet()` handles device-queue expiry, final-status extraction, path events, callbacks, and starting the head CQR through the discipline. `dasd_start_IO()` issues either classic or transport-mode CCW I/O and maps channel errors into retry, path verification, or autoquiesce behavior.

Interrupts enter `dasd_int_handler()`. It handles killed/timed-out requests, unsolicited/status interrupts, attention, ESE no-record/format cases, clear-pending completion, fast-path success, HPF errors, simple retry without ERP, and final error marking. Final CQR state is converted to `DONE`, `NEED_ERP`, or `TERMINATED` and callbacks wake either synchronous waiters or block processing.

## Dependencies
This file depends on S/390 channel subsystem APIs (`ccw_device_*`, `struct irb`, SCSW helpers), DASD internal headers, blk-mq and gendisk helpers, debugfs and s390 debug feature, timers/tasklets/workqueues/waitqueues, EER/proc/devmap/gendisk/ERP companion files, VM `diag210`, and architecture DMA/IDAL/TCW helpers.

## Integration Points
Discipline modules call exported helpers for allocation, synchronous request execution, queueing, timers, path events, online/offline, read-device-characteristics, and shutdown. The CCW bus uses `dasd_generic_probe()`, `dasd_generic_set_online()`, `dasd_generic_set_offline()`, `dasd_generic_remove()`, `dasd_generic_notify()`, and `dasd_generic_path_event()`. The block layer uses `dasd_mq_ops` and `dasd_device_operations`. Debug/profiling appears under debugfs `dasd/`, with optional global and per-device statistics. `request_module("dasd_diag_mod")` links runtime DIAG selection to the block Makefile module name.

## Risks
Concurrency is complex: device locks, block queue locks, per-hctx locks, waitqueues, timers, tasklets, and workqueues all interact. CQR status transitions must be exact or requests may be completed twice, leaked, stuck in clear-pending, or retried incorrectly. Offline and safe-offline paths depend on open-count and empty-queue checks. Path-loss, HPF/IFCC recovery, ESE formatting, and autoquiesce can requeue or stop devices from interrupt context and bottom halves. Profiling and debugfs state must be removed only after queues are drained. Discipline callbacks are trusted heavily, so mismatched magic, missing callback implementation, or incorrect `free_cp()` status propagates directly to block-layer errors.

## Test/Build Signals
Build signals include successful `CONFIG_DASD` compilation with profiling and EER both enabled and disabled, plus modular discipline builds. Runtime signals include clean DASD online/offline transitions, partition scan and capacity setup, blk-mq read/write completion, timeout cancellation behavior, path loss/restoration handling, debugfs statistics commands (`on`, `off`, `reset`), DIAG discipline autoload when requested, safe-offline queue drain, and correct shutdown waiting for empty queues.
