# Research: sources/linux/drivers/message/fusion/lsi/mpi_init.h

## Purpose

This header defines the LSI Fusion-MPT MPI initiator-mode message ABI. It covers normal SCSI I/O, extended SCSI IO32 with larger CDB/EEDP support, SCSI task management, and SCSI Enclosure Processor status messages.

## Important APIs/Data Structures

- `MSG_SCSI_IO_REQUEST` is the standard initiator I/O request. It identifies `TargetID`, `Bus`, LUN, CDB length, sense-buffer length/location, command `Control`, data length, sense buffer address, and an `SGE_IO_UNION` data SGL.
- `MSG_SCSI_IO_REPLY` reports SCSI status, SCSI state bits, IOC status/log info, transfer count, sense count, response info, and task tag.
- Standard SCSI I/O macros define sense width/location, command-determined data direction, LUN addressing masks, data direction, additional CDB length, task attributes, and task-management bits in the `Control` word.
- `MPI_SCSI_IO32_CDB_EEDP32`, `MPI_SCSI_IO32_CDB_EEDP16`, `MPI_SCSI_IO32_CDB_UNION`, `MPI_SCSI_IO32_ADDRESS`, and `MSG_SCSI_IO32_REQUEST` define the larger IO32 format with 32-byte CDB support, bidirectional length, EEDP reference/application tags, EEDP flags, block size, device address by SCSI ID or WWID, and multiple SGL offsets.
- `MSG_SCSIIO32_IO_REPLY` mirrors normal I/O reply fields and adds `BidirectionalTransferCount`.
- `MSG_SCSI_TASK_MGMT` and `MSG_SCSI_TASK_MGMT_REPLY` define task-management operations such as abort task, abort task set, target reset, bus reset, logical unit reset, clear task set, query task, and clear ACA.
- `MSG_SEP_REQUEST` and `MSG_SEP_REPLY` define enclosure slot status read/write operations by bus/target or enclosure/slot addressing.

## Control Flow

- Standard I/O starts with a filled `MSG_SCSI_IO_REQUEST`: target/bus/LUN select the device, `Control` selects direction and task attribute, `CDB` contains the command, and `SGL` describes the transfer buffer.
- Firmware completes with `MSG_SCSI_IO_REPLY`; host code checks `IOCStatus`, then interprets `SCSIStatus`, `SCSIState`, `SenseCount`, `ResponseInfo`, and `TransferCount`.
- IO32 follows the same request/reply model but uses `MSG_SCSI_IO32_REQUEST`, supports larger CDB forms and bidirectional/EEDP metadata, and can address a device by bus/target or WWID depending on `Flags`.
- Task management sends `MSG_SCSI_TASK_MGMT` with `TaskType`, LUN, and optionally `TaskMsgContext`; the reply reports task-management response code and termination count.
- SEP control sends `MSG_SEP_REQUEST` with `READ_STATUS` or `WRITE_STATUS`, an addressing mode flag, and slot status bits; `MSG_SEP_REPLY` returns IOC status and the resulting slot status.

## Dependencies

- The header depends on base MPI types and pointer aliases such as `U8`, `U16`, `U32`, `U64`, and `MPI_POINTER`.
- Data transfer uses `SGE_IO_UNION` and `SGE_SIMPLE_UNION`, so the common MPI scatter-gather definitions must be available.
- Reply interpretation depends on common MPI status fields `IOCStatus` and `IOCLogInfo`.
- The SCSI status and response-info constants encode SAM/FCP/SPI meanings, while enclosure status bits model SEP/SES-like slot state.

## Integration Points

- Block/SCSI host drivers use `MSG_SCSI_IO_REQUEST` and `MSG_SCSI_IO_REPLY` as the main command submission and completion ABI to Fusion-MPT firmware.
- Protection-information and large-CDB paths use IO32 structures, especially the EEDP flags and application/reference tag fields.
- Error recovery integrates through SCSI task management messages for aborts, resets, query task, clear task set, and clear ACA.
- Enclosure management integrates through SEP request/reply messages, with slot status bits covering identify, remove/insert readiness, bypass, activity, fault, rebuild, hot spare, and array state.
- Fibre Channel environments integrate through extended SCSI status values such as `MPI_SCSI_STATUS_FCPEXT_DEVICE_LOGGED_OUT`, `MPI_SCSI_STATUS_FCPEXT_NO_LINK`, and `MPI_SCSI_STATUS_FCPEXT_UNASSIGNED`.

## Risks

- `Control` and `MsgFlags` are densely packed. Incorrect direction, task attribute, CDB length, or sense-buffer flags can cause data corruption, missing sense data, or rejected firmware commands.
- Standard I/O and IO32 have similar but not identical masks and field layouts. Mixing the two can misplace SGLs, CDBs, EEDP metadata, or device addressing.
- Sense and response information are only valid when the corresponding state bits are set; consuming them unconditionally can surface stale or meaningless data.
- Task management flags include transport-specific reset options and "do not send task IU"; using them without matching the target transport can change recovery behavior.
- SEP request and reply slot-status bit names overlap but are not identical; request-only actions and reply-only observations should not be treated as the same semantic set.

## Test/Build Signals

- Build signal: consumers must compile with the base MPI type definitions and SGE unions available.
- ABI signal: field offsets in the comments are the expected wire offsets for normal I/O, IO32, task management, and SEP messages.
- Runtime signal: successful command submission should produce matching `MsgContext`, sane `TransferCount`, and valid `IOCStatus`; check-condition paths should set autosense-related state and sense counts.
- Recovery signal: abort task, logical unit reset, target reset, query task, and clear ACA should return expected task-management response codes and termination counts.
- SEP signal: read/write slot status tests should verify both bus/target and enclosure/slot addressing modes where firmware supports them.
