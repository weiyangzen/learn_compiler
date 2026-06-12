# Research: sources/linux/include/scsi/scsi.h

## Purpose
`scsi.h` provides public constants and small helpers used by SCSI initiator code. It centralizes core timeout values, status helpers, scan wildcards, legacy ioctl numbers, mode-select headers, well-known LUN identifiers, and SCSI level constants.

## Important APIs/Data Structures
- `enum scsi_timeouts` defines the default error-handler timeout.
- `struct ccs_modesel_head` describes the standard mode-select header and block descriptor prefix.
- Well-known LUN constants and `scsi_is_wlun()` identify SAM well-known logical units.
- `enum scsi_disposition` and `enum scsi_qc_status` define internal completion/retry outcomes and queuecommand rejection statuses.
- Macros such as `status_byte()`, `host_byte()`, and sense-field helpers decode result values.
- `scsi_status_is_check_condition()` and `scsi_status_is_good()` classify command results.

## Control Flow
This header supplies decision helpers rather than a control loop. Queuecommand callers and completion paths use `scsi_qc_status` to decide whether to block device/target/host queues, while result handlers use status predicates to decide normal completion versus sense/error handling.

## Dependencies
It includes `scsi_common.h`, `scsi_proto.h`, and `scsi_status.h`, plus Linux integer types and `HZ` via `asm/param.h`.

## Integration Points
The constants are consumed across SCSI midlayer, low-level drivers, ioctl paths, and protocol-specific transports. The status helpers are especially important for EH, passthrough, and SG-style result reporting.

## Risks
The SCSI result integer packs status and host bytes, so incorrect masking or shifting can misclassify errors. `scsi_status_is_good()` intentionally ignores bit 0 for legacy behavior, which is a compatibility choice that can surprise newer SCSI-3 interpretations.

## Test/Build Signals
Build signals are broad because most SCSI files include this header. Runtime signals include correct queue blocking on `SCSI_MLQUEUE_*`, correct CHECK CONDITION detection, ioctl compatibility, and well-known LUN scanning behavior.
