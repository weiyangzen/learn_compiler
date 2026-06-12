# Research: sources/linux/include/scsi/scsi_ioctl.h

## Purpose
`scsi_ioctl.h` defines legacy SCSI ioctl numbers and kernel helpers for issuing generic ioctl commands, SG_IO header conversion, and command permission checks.

## Important APIs/Data Structures
- Ioctl constants include `SCSI_IOCTL_SEND_COMMAND`, `TEST_UNIT_READY`, `START_UNIT`, `STOP_UNIT`, `DOORLOCK`, and `DOORUNLOCK`.
- Removal-control constants are `SCSI_REMOVAL_PREVENT` and `SCSI_REMOVAL_ALLOW`.
- Kernel-only structs include `Scsi_Ioctl_Command`, `Scsi_Idlun`, and `Scsi_FCTargAddress`.
- Kernel helpers include `scsi_ioctl_block_when_processing_errors()`, `scsi_ioctl()`, `get_sg_io_hdr()`, `put_sg_io_hdr()`, and `scsi_cmd_allowed()`.

## Control Flow
Device file ioctl handlers route recognized commands to `scsi_ioctl()`, which checks write permissions, blocks or fails while EH is active as needed, copies SG_IO headers for passthrough, and submits or rejects commands based on policy.

## Dependencies
The header exposes user-visible constants and, under `__KERNEL__`, depends on SCSI device, gendisk, and SG_IO header declarations.

## Integration Points
It integrates SCSI character/block device file operations with the SCSI midlayer and SG passthrough ABI. The door lock constants overlap with removable-media behavior in `scsi_device`.

## Risks
Legacy ioctl ABIs must remain stable. Permission filtering in `scsi_cmd_allowed()` is security-sensitive. Blocking behavior during EH must avoid both unsafe command injection and user-visible indefinite hangs.

## Test/Build Signals
Build signals include kernel and UAPI-style inclusion paths. Runtime signals include SG_IO passthrough, removable-media lock/unlock, reset/ioctl behavior during EH, and 32-bit compatibility header conversion.
