# Research: sources/linux/drivers/s390/cio/device_fsm.c

## Purpose
`device_fsm.c` is the central finite-state machine for s390 CCW device lifecycle handling. It drives recognition, online/offline transitions, path verification completion, timeout recovery, not-operational/disconnected handling, basic-sense waiting, CMF state changes, quiesce, and delivery of device-driver notifications.

## Important APIs and Data Structures
- Exports `ccw_device_set_timeout()` and defines public helpers such as `ccw_device_recognition()`, `ccw_device_online()`, `ccw_device_offline()`, `ccw_device_verify_done()`, `ccw_device_notify()`, `ccw_device_kill_io()`, and `ccw_device_trigger_reprobe()`.
- Uses `struct ccw_device_private` state, flags, path masks, `timer`, `wait_q`, `dma_area->irb`, and `intparm` from `io_sch.h`.
- Uses `dev_jumptable[NR_DEV_STATES][NR_DEV_EVENTS]` to dispatch `DEV_EVENT_NOTOPER`, `DEV_EVENT_INTERRUPT`, `DEV_EVENT_TIMEOUT`, and `DEV_EVENT_VERIFY`.
- Uses fake IRB types `FAKE_CMD_IRB` and `FAKE_TM_IRB` to preserve driver-visible completion semantics when I/O is queued during verification.

## Control Flow
- `ccw_device_timeout()` runs under the device lock, optionally logs detailed ORB/SCHIB state, and injects `DEV_EVENT_TIMEOUT`.
- Recognition enables the subchannel, starts SENSE ID, then `ccw_device_sense_id_done()` funnels outcomes into `ccw_device_recog_done()`, which updates path masks, handles disconnected reprobe, and registers or rebinds devices as needed.
- Online processing enables the subchannel and starts PGID/path verification; `ccw_device_verify_done()` updates the SCHIB, handles delayed verification, finalizes state, emits fake completions, reports path events, and detects broken paths.
- Normal online interrupts call `ccw_device_irq()`, which separates unsolicited from solicited IRBs, accumulates status, starts basic sense if needed, and calls the device handler when status is final enough.
- Timeouts and explicit kills use cancel/halt/clear retries and report `ERR_PTR(-ETIMEDOUT)` or `ERR_PTR(-EIO)` to the driver.

## Dependencies
- Depends on low-level CIO helpers from `cio.h`, `ioasm.h`, and `css.h` for subchannel enable/disable, SCHIB updates, cancellation, and evaluation scheduling.
- Depends on recognition and path helper files through `ccw_device_sense_id_start()`, `ccw_device_verify_start()`, and `ccw_device_disband_start()`.
- Uses channel-path helpers from `chp.h`, CHSC data, debug logging, timers, wait queues, and SCSW/IRB decoding macros.

## Integration Points
- Device drivers receive notifications through `cdev->drv->notify`, `cdev->drv->path_event`, and `cdev->handler`.
- The CSS layer is notified through `io_subchannel_recog_done()`, `css_schedule_eval()`, `css_schedule_eval_all()`, and todo scheduling.
- CMF integration appears through `retry_set_schib()`, `cmf_retry_copy_block()`, and `CDEV_TODO_ENABLE_CMF`.
- QDIO and other users depend on consistent online/offline and interrupt-handler semantics.

## Risks
- State transitions are lock-sensitive; most paths assume `cdev->ccwlock` or the subchannel lock is already held.
- Delayed verification and fake IRB delivery are subtle: mishandling `doverify`, `fake_irb`, or `intparm` can lose completions or reorder driver-visible events.
- Path masks (`lpm`, `vpm`, `opm`, broken/new/gone masks) are maintained in several functions and can produce stale routing if not updated atomically with SCHIB refreshes.
- The file contains apparent duplicate tokens in this snapshot, including a duplicated `ccw_device_sense_id_done` declaration/body marker and duplicate comment line, which are build-risk signals in this subset.

## Test/Build Signals
- Build coverage should compile the s390 CIO device core with this file and its direct collaborators (`device_id.c`, `device_pgid.c`, `device_status.c`, `device_ops.c`).
- Runtime signals include CIO debug events, `ccw_timeout_log` boot parameter output, path-event callbacks, and wait queue completions for online/offline/verification paths.
- Important regression scenarios are recognition success/failure, boxed devices, disconnected reprobe, no-path recovery, timeout kill, unsolicited unit check requiring basic sense, and delayed verification during active I/O.
