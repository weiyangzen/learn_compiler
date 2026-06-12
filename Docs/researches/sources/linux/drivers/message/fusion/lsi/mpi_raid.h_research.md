# Research: sources/linux/drivers/message/fusion/lsi/mpi_raid.h

## Purpose

`mpi_raid.h` defines MPI Integrated RAID command, passthrough, and mailbox message layouts. It gives host drivers the request/reply structures and action constants needed to manage RAID volumes, physical disks, resync/scrub rates, device firmware update mode, and low-level physical-disk I/O.

## Important APIs/Data Structures

- `MSG_RAID_ACTION_REQUEST` carries `Action`, volume and physical-disk identifiers, `ActionDataWord`, and an `ActionDataSGE`.
- RAID actions include status, indicator structure retrieval, create/delete/enable/disable volume, quiesce/enable physical I/O, physical disk online/offline/create/delete/fail/replace, activate/inactivate volume, set resync/data-scrub rate, device firmware update mode, and set volume name.
- `MSG_RAID_ACTION_REPLY` returns `ActionStatus`, `IOCStatus`, `IOCLogInfo`, `VolumeStatus`, and `ActionData`.
- `MPI_RAID_VOL_INDICATOR` reports `TotalBlocks` and `BlocksRemaining`.
- `MSG_SCSI_IO_RAID_PT_REQUEST` and reply structures allow SCSI I/O passthrough to a physical disk using CDB, LUN, control, data length, sense buffer address, and SGL.
- `MSG_MAILBOX_REQUEST` and `MSG_MAILBOX_REPLY` define a generic 10-byte command mailbox path with SGL-backed payload.

## Control Flow

The normal flow is action request to firmware, reply status interpretation, and optional SGE data exchange for actions with larger payloads. Passthrough I/O follows the SCSI command model: submit CDB and data SGL, then inspect SCSI status/state, transfer count, sense count, and response information. Mailbox messages provide another request/reply path for command-specific firmware interactions.

## Dependencies

The header depends on MPI scalar types, `MPI_POINTER`, and SGL unions such as `SGE_SIMPLE_UNION` and `SGE_IO_UNION`. It shares common reply semantics through `IOCStatus` and `IOCLogInfo`; SAS-specific or IR-specific `IOCLogInfo` values can be decoded through `mpi_log_sas.h`.

## Integration Points

It integrates with storage management paths that maintain Fusion MPT Integrated RAID state, physical disk inventory, and maintenance operations. It also connects to SCSI passthrough handling, sense-buffer management, and event handling in `mpi_ioc.h` for RAID status changes and IR/IR2 events.

## Risks

- `ActionDataWord` is action-specific; reusing flags under the wrong action can request destructive behavior such as deleting physical disks or zeroing LBA0.
- Device firmware update mode encodes a timeout in bits masked by `MPI_RAID_ACTION_ADATA_MASK_FW_UPDATE_TIMEOUT`; callers must shift and bound it correctly.
- Passthrough requests expose physical disks directly, so SCSI CDB direction, data length, and SGL construction must match the command.
- The mailbox request comment contains a typo, but the structure layout is still ABI-sensitive and should not be cleaned up in ways that alter names or fields.

## Test/Build Signals

Build signals include successful compilation with the SGL definitions and users of RAID action constants. Runtime signals include expected `ActionStatus` values, correct `IOCStatus`/`IOCLogInfo` on failure, accurate passthrough transfer and sense counts, and no structure-size drift from documented offsets.
