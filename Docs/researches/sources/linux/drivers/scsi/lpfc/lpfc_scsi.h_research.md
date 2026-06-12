# Research: sources/linux/drivers/scsi/lpfc/lpfc_scsi.h

## Purpose

`lpfc_scsi.h` defines the SCSI/FCP-facing data formats and constants shared by the LPFC SCSI implementation. It provides FCP command and response wire-structure layouts, per-rport and per-LUN OAS metadata structures, small list helper macros, SCSI DMA buffer sizing constants, OAS search sentinel values, Fibre Channel speed compatibility defines, and buffer-size limits used by LPFC SCSI/debug paths.

## Important APIs/Data Structures

- `struct lpfc_rport_data` stores the LPFC node pointer associated with an FC remote port.
- `struct lpfc_device_id` identifies a LUN by vport WWPN, target WWPN, and LUN number.
- `struct lpfc_device_data` wraps OAS/FOF per-LUN state: list membership, rport data, device identity, priority, OAS enablement, and current availability.
- `struct fcp_rsp` models the FCP response payload, including response and sense validity bits, residual flags, SCSI status byte, residual count, sense length, response length, response info code, and inline sense buffer.
- `struct fcp_cmnd` and `struct fcp_cmnd32` model FCP command payloads with a SCSI LUN, FCP control bytes, 16-byte or 32-byte CDB storage, and big-endian transfer length.
- Task attribute and task-management constants such as `SIMPLE_Q`, `ORDERED_Q`, `FCP_LUN_RESET`, and `FCP_TARGET_RESET` are the command-control values written into `fcpCntl1` and `fcpCntl2`.
- Direction constants `WRITE_DATA` and `READ_DATA` are used in FCP control byte 3.
- `list_remove_head()` and `list_get_first()` are convenience macros for LPFC list-head operations.

## Control Flow

This header has no runtime control flow of its own. Its definitions are consumed by `lpfc_scsi.c` when preparing and completing SCSI/FCP I/O.

The normal command path fills `struct fcp_cmnd` or `struct fcp_cmnd32`, copies a SCSI CDB into `fcpCdb`, sets `fcpCntl1` to a queue attribute such as `SIMPLE_Q`, sets `fcpCntl3` to `READ_DATA`, `WRITE_DATA`, or zero, and writes the FCP transfer length in big-endian form. For longer CDBs, the 32-byte command variant is selected.

The completion path interprets `struct fcp_rsp`. It checks `RSP_LEN_VALID`, `SNS_LEN_VALID`, `RESID_OVER`, and `RESID_UNDER`, reads `rspStatus3` as the SCSI status byte, copies sense data from `rspSnsInfo`/response-info-adjacent storage, and maps task-management response codes such as `RSP_TM_NOT_SUPPORTED` or `RSP_TM_NOT_COMPLETED` to SCSI EH success/failure.

The OAS path stores `struct lpfc_device_data` in `sdev->hostdata` when FOF/OAS is enabled. Code using `lpfc_rport_data_from_scsi_device()` must account for this indirection and retrieve `device_data->rport_data` instead of assuming `hostdata` is directly an `lpfc_rport_data`.

## Dependencies

The header depends on LPFC types defined elsewhere, including `struct lpfc_hba`, `struct lpfc_nodelist`, and `struct lpfc_name`. It also uses Linux list infrastructure through `struct list_head`, SCSI LUN representation through `struct scsi_lun`, and fixed-width/endian types such as `uint8_t`, `uint32_t`, `uint64_t`, and `__be32`.

The FCP response constants mirror Fibre Channel Protocol status and response information fields. The optional `FC_PORTSPEED_128GBIT` and `FC_PORTSPEED_256GBIT` defines provide compatibility when the surrounding FC transport headers do not provide those speed bits.

## Integration Points

- `lpfc_scsi.c` includes this header for FCP command/response structures, queue/task management constants, OAS metadata structures, and SCSI DMA sizing.
- SCSI device lifecycle code uses `struct lpfc_device_data` to track OAS LUN state and to decide whether `sdev->hostdata` points directly to rport data or to the OAS wrapper.
- FCP task-management code writes `FCP_LUN_RESET`, `FCP_TARGET_RESET`, and related constants into `fcpCntl2` before issuing TMFs.
- Completion and error handling code uses `RSP_*`, `SNS_*`, and residual constants to decode target responses and sense payloads.
- DMA allocation code uses `LPFC_SCSI_DMA_EXT_SIZE` and `LPFC_BPL_SIZE` as sizing inputs for command, response, and buffer-list storage.

## Risks

- These structures represent wire-visible FCP layouts, so field order, width, and endianness annotations must stay aligned with FCP expectations.
- `fcp_cmnd` and `fcp_cmnd32` differ only by CDB capacity; using the wrong variant can truncate long CDBs or write the transfer length at the wrong offset.
- `rspSnsLen` and `rspRspLen` are big-endian response fields; consumers must convert before sizing copies or validating response lengths.
- `lpfc_device_data` changes the meaning of `sdev->hostdata` under FOF/OAS, so direct casts to `lpfc_rport_data` are unsafe in OAS-enabled paths.
- The list helper macros remove entries without additional locking; callers must already hold the appropriate list lock.

## Test/Build Signals

Build signals include clean compilation of all LPFC SCSI code that includes this header, especially paths that instantiate `struct fcp_cmnd32`, inspect `struct fcp_rsp`, and use `struct lpfc_device_data` under OAS/FOF.

Runtime signals include correct command setup for 16-byte and 32-byte CDBs, correct SCSI status/sense/residual interpretation from FCP responses, successful task-management response decoding, and stable OAS LUN enable/disable/listing behavior. Any change to these definitions should be tested with normal I/O, long-CDB commands, task-management resets, residual underrun/overrun responses, and OAS-enabled device discovery if FOF is configured.
