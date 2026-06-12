# Research: sources/linux/drivers/scsi/scsi_error.c

## Purpose

`scsi_error.c` implements SCSI timeout handling, command disposition, error-handler scheduling, recovery escalation, reset reporting, sense-data helpers, and ioctl-triggered reset handling. It is the main SCSI error recovery engine for the mid-layer.

The file decides whether a failed command can be retried, must be passed upward, should be requeued, or requires the per-host error-handler thread to run. When recovery is needed, it progresses from sense collection and device readiness checks through START UNIT, device reset, target reset, bus reset, host reset, and finally device offlining.

## Important APIs and Data Structures

- `scsi_timeout()` is the block-layer timeout callback for normal SCSI requests.
- `scsi_schedule_eh()` schedules host-wide error handling without a specific command.
- `scsi_eh_scmd_add()` moves a command into the host error queue and wakes the error handler when all busy commands are accounted for.
- `scsi_check_sense()` interprets normalized sense data and returns a SCSI disposition.
- `scsi_decide_disposition()` interprets host byte, status byte, sense data, retry limits, and failfast flags for normal command completion.
- `scsi_error_handler()` is the per-host kernel thread entry point.
- `scsi_eh_prep_cmnd()` and `scsi_eh_restore_cmnd()` temporarily hijack an existing command for error-handler commands.
- `scsi_eh_get_sense()`, `scsi_eh_ready_devs()`, and `scsi_eh_flush_done_q()` are exported recovery helpers.
- `scsi_report_bus_reset()` and `scsi_report_device_reset()` mark affected devices as reset and expecting check-condition/unit-attention.
- `scsi_ioctl_reset()` handles privileged SG reset requests.
- `scsi_command_normalize_sense()` and `scsi_get_sense_info_fld()` are exported sense helpers.

Key state lives in `struct Scsi_Host` fields such as `eh_cmd_q`, `eh_abort_list`, `host_failed`, `host_eh_scheduled`, `ehandler`, `eh_action`, `eh_deadline`, `last_reset`, `host_wait`, and `tmf_work_q`, plus per-command fields such as `eh_entry`, `eh_eflags`, `state`, `result`, `sense_buffer`, `retries`, and `allowed`.

## Control Flow

Timeout handling starts in `scsi_timeout()`. It logs the timeout, updates counters, gives the low-level driver `eh_timed_out()` a chance to resolve or reset the timer, marks the command complete if not already completed, and either schedules an abort through `scsi_abort_command()` or sends the command directly to full error handling with `scsi_eh_scmd_add()`.

Abort handling is asynchronous. `scsi_abort_command()` links the command on `eh_abort_list` and queues delayed work on the host TMF workqueue. `scmd_eh_abort_handler()` invokes the host `eh_abort_handler`, marks the command timed out on success, then either retries it through `scsi_queue_insert()` or finishes it. Failed or expired aborts are escalated by moving the command to `eh_cmd_q`.

Normal completion disposition flows through `scsi_decide_disposition()`. Host byte values can pass errors upward, retry, requeue, or fail into the error handler. Status byte handling covers good status, busy and task set full, check condition, reservation conflict, and obsolete good-like statuses. Sense handling goes through `scsi_check_sense()`, which also raises device events for important unit-attention ASC/ASCQ pairs.

The error-handler thread sleeps until either `host_eh_scheduled` is set or `host_failed` equals the host busy count. On wake, it resumes the host for runtime PM, delegates to a transport-specific `eh_strategy_handler()` if present, otherwise calls `scsi_unjam_host()`, clears `host_failed`, restarts operations, and releases runtime PM.

Default recovery in `scsi_unjam_host()` splices `eh_cmd_q` into a local work queue, tries to collect missing sense with `scsi_eh_get_sense()`, and if unresolved calls `scsi_eh_ready_devs()`. The ready-device path escalates through START UNIT, bus-device reset, target reset, bus reset, host reset, and offlining. Commands that recover move to `done_q`; `scsi_eh_flush_done_q()` either retries them or finishes them with an error.

Error-handler commands use `scsi_send_eh_cmnd()`. It saves the original command, installs a REQUEST SENSE or recovery CDB, submits directly through the host `queuecommand()` callback, waits on a completion supplied by `scsi_eh_done()`, aborts or escalates if the command times out, then restores the original command fields.

`scsi_ioctl_reset()` builds a temporary request and command, sets `tmf_in_progress`, invokes reset callbacks according to the requested reset level and escalation flag, wakes waiters, runs host queues, and releases runtime PM.

## Dependencies

This file depends on blk-mq timeout and request objects, SCSI host/device/driver/transport definitions, device-handler callbacks, runtime PM helpers, kthreads, delayed work, completions, RCU, spinlocks, jiffies, sense parsing utilities, SG ioctl constants, and tracepoints.

Local dependencies include `scsi_priv.h`, `scsi_logging.h`, and `scsi_transport_api.h`. It calls into queueing and completion helpers implemented in `scsi_lib.c`, including `scsi_queue_insert()`, `scsi_finish_command()`, `scsi_run_host_queues()`, `scsi_alloc_request()`, and `scsi_device_set_state()`.

## Integration Points

- `scsi_lib.c` calls `scsi_decide_disposition()`, `scsi_timeout()`, `scsi_eh_scmd_add()`, `scsi_eh_done()`, and `scsi_command_normalize_sense()` during normal request dispatch and completion.
- Host drivers provide error callbacks in `struct scsi_host_template`: abort, device reset, target reset, bus reset, host reset, queuecommand, timeout, and optional retry policy.
- Device handlers can override sense handling through `sdev->handler->check_sense`.
- Transport classes can supply `eh_strategy_handler()` and influence transport-offline behavior.
- User ioctl handling in `scsi_ioctl.c` dispatches `SG_SCSI_RESET` to `scsi_ioctl_reset()`.

## Risks

- Error recovery depends on precise accounting between `host_failed`, `SCMD_STATE_INFLIGHT`, and `scsi_host_busy()`. Ordering mistakes can miss wakeups or run EH too early.
- The same `struct scsi_cmnd` is temporarily repurposed for EH commands. Save/restore coverage must track every field touched by normal I/O, integrity, encryption, sense, and driver-private paths.
- Reset escalation has hardware-visible side effects and uses driver callbacks that may block or fail. Missing callbacks cause escalation to continue or fail.
- `eh_deadline` and `last_reset` can suppress aborts, sense collection, and reset attempts; incorrect timing can either over-recover or offline devices prematurely.
- Sense handling encodes many SCSI-specific exceptions. Changes to ASC/ASCQ interpretation can alter upper-layer error reporting and retry behavior.
- `scsi_ioctl_reset()` allocates a synthetic request outside normal blk-mq allocation, so initialization must stay aligned with fields expected by reset callbacks.

## Test/Build Signals

- Build coverage requires SCSI EH, SG ioctl, transport, device-handler, tracepoint, and blk-mq APIs to agree.
- Timeout tests should cover driver-handled timeouts, timer reset, abort success with retry, abort failure escalation, and duplicate completion suppression.
- Sense tests should cover unit attention events, medium errors, no-space/data-protect mapping, duration-limit timeouts, reservation conflicts, and device-handler override behavior.
- Recovery tests should exercise sense collection, START UNIT, each reset level, `FAST_IO_FAIL`, EH deadline expiration, and final device offlining.
- Runtime PM and teardown tests should ensure the EH thread resumes and releases hosts correctly and exits cleanly during host removal.
