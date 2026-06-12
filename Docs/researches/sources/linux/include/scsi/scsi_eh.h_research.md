# Research: sources/linux/include/scsi/scsi_eh.h

## Purpose
`scsi_eh.h` declares SCSI error-handling helpers for finishing recovered commands, reporting resets, blocking during EH, normalizing command sense, preparing replacement EH commands, and restoring original command state.

## Important APIs/Data Structures
- EH queue helpers: `scsi_eh_finish_cmd()` and `scsi_eh_flush_done_q()`.
- Reset notifications: `scsi_report_bus_reset()` and `scsi_report_device_reset()`.
- Sense helpers: `scsi_command_normalize_sense()`, `scsi_check_sense()`, `scsi_sense_is_deferred()`, and `scsi_get_sense_info_fld()`.
- `scsi_ioctl_reset()` services reset ioctls through EH.
- `struct scsi_eh_save` captures command/request state before an EH command overwrites the CDB, data direction, buffers, protection operation, residual, result, and optional encryption fields.
- `scsi_eh_prep_cmnd()` and `scsi_eh_restore_cmnd()` swap command state for EH operations and restore it afterward.

## Control Flow
When a command fails or times out, SCSI EH may block normal I/O, inspect sense, prepare a REQUEST SENSE or reset-related command using `scsi_eh_prep_cmnd()`, queue recovery work, finish recovered commands onto a done queue, flush completions, and restore original command state when needed.

## Dependencies
The header depends on scatterlists, `scsi_cmnd.h`, and `scsi_common.h`, and optionally block inline-encryption fields.

## Integration Points
It is used by SCSI core EH, low-level reset handlers, ioctl reset paths, and transports that need to coordinate blocking or timeout decisions.

## Risks
Saving and restoring command state must be exact; missing fields can corrupt the original request after EH. Deferred sense detection affects retry/fail decisions. Blocking while processing errors must be balanced against avoiding deadlocks with recovery threads.

## Test/Build Signals
Build signals include SCSI EH users and optional inline-encryption configurations. Runtime signals include timeout recovery, abort/reset reporting, sense-based retry decisions, ioctl resets, and restored command state after REQUEST SENSE or reset operations.
