# Research: sources/linux/drivers/scsi/scsi_lib.c

## Purpose

`scsi_lib.c` is the central SCSI queueing and command library. It bridges block blk-mq requests to `struct scsi_cmnd`, prepares scatter-gather and protection buffers, enforces host/target/device queue limits, dispatches commands to low-level drivers, completes or retries requests, manages device state transitions, emits device events, implements common SCSI command helpers, and provides VPD identifier formatting.

This file is the main mid-layer execution path for normal I/O and passthrough commands.

## Important APIs and Data Structures

- Request execution and retry helpers: `scsi_execute_cmd()`, `scsi_queue_insert()`, `scsi_failures_reset_retries()`.
- Completion helpers: `scsi_done()`, `scsi_done_direct()`, `scsi_io_completion()`, `scsi_free_sgtables()`.
- Request and tag setup: `scsi_alloc_request()`, `scsi_alloc_sgtables()`, `scsi_mq_setup_tags()`, `scsi_mq_free_tags()`, `scsi_init_limits()`.
- Internal command helpers: `scsi_get_internal_cmd()`, `scsi_put_internal_cmd()`, `scsi_device_from_queue()`.
- Queue control: `scsi_block_requests()`, `scsi_unblock_requests()`, `scsi_device_quiesce()`, `scsi_device_resume()`, `scsi_target_quiesce()`, `scsi_target_resume()`, `scsi_internal_device_block_nowait()`, `scsi_internal_device_unblock_nowait()`, `scsi_block_targets()`, `scsi_target_unblock()`, `scsi_host_block()`, `scsi_host_unblock()`.
- Common commands: `scsi_mode_select()`, `scsi_mode_sense()`, `scsi_test_unit_ready()`.
- State and event APIs: `scsi_device_set_state()`, `sdev_evt_alloc()`, `sdev_evt_send()`, `sdev_evt_send_simple()`, `scsi_evt_thread()`.
- Mapping and metadata helpers: `scsi_kmap_atomic_sg()`, `scsi_kunmap_atomic_sg()`, `sdev_disable_disk_events()`, `sdev_enable_disk_events()`.
- VPD helpers: `scsi_vpd_lun_id()`, `scsi_vpd_lun_serial()`, `scsi_vpd_tpg_id()`, `scsi_build_sense()`.

Important data structures include `struct scsi_cmnd`, `struct scsi_device`, `struct scsi_target`, `struct Scsi_Host`, `struct request`, `struct blk_mq_tag_set`, `struct scsi_data_buffer`, `struct scsi_failures`, `struct scsi_failure`, `struct scsi_exec_args`, `struct scsi_mode_data`, and `struct scsi_event`.

## Control Flow

Host setup calls `scsi_init_sense_cache()` and `scsi_mq_setup_tags()`. The tag setup computes command-private size from `struct scsi_cmnd`, low-level driver private bytes, inline scatterlists, optional protection data, queue count, queue depth, reserved tags, blocking mode, and host tagset sharing, then allocates a blk-mq tag set with SCSI-specific operations.

Command allocation starts with `scsi_alloc_request()` or blk-mq request initialization. `scsi_mq_init_request()` allocates a sense buffer and optional protection data pointers. Before dispatch, `scsi_queue_rq()` checks device state, target queue availability, host recovery, host queue availability, and request preparation. `scsi_prepare_cmd()` initializes command fields, sets data direction, assigns inline scatterlist storage, lets device handlers prepare passthrough or normal requests, and invokes the upper-layer driver's `init_command()` for filesystem I/O.

Dispatch sets residual and sense buffers, marks the request started, and calls either `queue_reserved_command()` for reserved requests or `scsi_dispatch_cmd()` for normal requests. `scsi_dispatch_cmd()` checks deleted or blocked devices, embeds LUN bits for old devices if needed, validates CDB length against host limits, traces/logs, and calls the low-level driver's `queuecommand()`. Rejections are normalized to SCSI mid-layer queue busy reasons.

Completion begins when a driver calls `scsi_done()` or `scsi_done_direct()`. `scsi_done_internal()` suppresses duplicate completions, routes EH-submitted commands to `scsi_eh_done()`, ignores reset-ioctl completions, and completes the blk-mq request. `scsi_complete()` updates counters, asks `scsi_decide_disposition()` for the command outcome, then finishes, retries, requeues, or sends the command to error handling. Successful upper-layer completion eventually reaches `scsi_io_completion()`, which translates result codes to block status, accounts good bytes, handles partial failure boundaries, retries or reprepares commands, and ends requests through `scsi_end_request()`.

Queue throttling is layered. Device budgets use `sbitmap` tokens, targets use `target_busy` and `target_blocked`, hosts use `host_blocked` and `host_self_blocked`, and starved devices are linked on `shost->starved_list`. Completion unbusy paths release tokens and counters and schedule queue restarts through `scsi_run_queue_async()`.

`scsi_execute_cmd()` is the synchronous helper used by ioctl, scan, mode sense/select, and EH-adjacent code. It allocates a request, optionally maps a kernel buffer, fills a CDB, executes at the queue head, applies optional `struct scsi_failures` passthrough retry policy, zeros residual garbage at the tail of inbound buffers, copies sense/residual outputs, and frees the request.

Device state management is explicit. `scsi_device_set_state()` enforces legal transitions among created, running, quiesced, offline, blocked, cancel, and deleted states. Quiesce/resume and block/unblock helpers combine state transitions with blk-mq PM-only mode, queue freezing, quiescing, unquiescing, and host/target iteration.

The later utility paths emit uevents for queued `struct scsi_event` entries, map offsets into scatterlists atomically, track disk-event disable nesting, and parse cached VPD pages under RCU to produce stable LUN IDs, serial numbers, and target port group IDs.

## Dependencies

This file depends heavily on blk-mq, block integrity, scatterlist APIs, DMA-related queue limits, workqueues, runtime request accounting, SCSI device/host/driver/transport definitions, SCSI device handlers, tracepoints, sense parsing and building helpers, and logging helpers.

Local dependencies include `scsi_debugfs.h`, `scsi_priv.h`, and `scsi_logging.h`. It includes `scsi_lib_test.c` when `CONFIG_SCSI_LIB_KUNIT_TEST` is enabled.

## Integration Points

- Host lifecycle code calls `scsi_init_sense_cache()`, `scsi_mq_setup_tags()`, `scsi_mq_free_tags()`, and `scsi_exit_queue()`.
- Low-level drivers receive commands through `hostt->queuecommand()`, optional reserved-command and commit callbacks, queue mapping, polling, and command-private init/exit callbacks.
- Upper-level SCSI drivers supply `init_command()` and optional `uninit_command()` callbacks for normal I/O.
- Error handling in `scsi_error.c` consumes `scsi_queue_insert()`, `scsi_run_host_queues()`, `scsi_done()` routing, `scsi_device_set_state()`, and sense helpers.
- Debugfs integrates through `scsi_show_rq()` in the blk-mq ops table.
- Device handlers can influence command preparation through `sdev->handler->prep_fn`.

## Risks

- Queue accounting is highly coupled. Budget tokens, target busy counts, host inflight bits, starved lists, and error-handler wakeups must unwind on every failure label.
- `RQF_DONTPREP` marks ownership of prepared command resources. Missing uninit on error or requeue paths can leak scatterlists or driver-private resources.
- Completion paths run in interrupt context in some cases, so queue restart and cleanup use deferred work and careful references to avoid destroyed queues.
- Passthrough and normal requests share much of the machinery but have different preparation, retry, sense, and ABI expectations.
- Device state transitions are strict; illegal state changes log errors and return `-EINVAL`, which can strand queues if callers assume success.
- VPD parsing trusts cached page structure enough to iterate descriptor lengths; malformed page data would affect identifier generation.
- The KUnit test file is included directly into this C file, so static helper names and test compilation depend on inclusion order.

## Test/Build Signals

- Build coverage should include configurations with block debugfs, protection information, inline encryption, pktcdvd module export, and `CONFIG_SCSI_LIB_KUNIT_TEST`.
- Queue tests should exercise device, target, and host busy paths; starved-list restart; host recovery rejection; reserved requests; and low-level driver `queuecommand()` rejection.
- Completion tests should cover good completion, partial completion, recovered errors, check condition, busy/task-set-full, no-retry failfast, reprepare, delayed retry, and EH escalation.
- State tests should cover legal and illegal transitions, quiesce/resume nesting by caller, block/unblock across devices, targets, and hosts.
- Helper tests should cover `scsi_execute_cmd()` retry policy, mode sense fallback from 10-byte to 6-byte commands, residual zeroing, VPD ID formatting, and `scsi_build_sense()`.
