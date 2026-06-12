# Research: sources/linux/include/scsi/fc/fc_fcp.h

## Purpose
`fc_fcp.h` defines Fibre Channel Protocol for SCSI IU layouts, FCP service parameter flags, task management flags, command/response fields, residual/status bits, SRR request layout, and FC-4 feature bits.

## Important APIs/Data Structures
Command structures are `struct fcp_cmnd` and `struct fcp_cmnd32`, with fixed expected lengths and CDB extension macros. Transfer and response structures include `struct fcp_txrdy`, `struct fcp_resp`, `struct fcp_resp_ext`, `struct fcp_resp_rsp_info`, `struct fcp_resp_with_ext`, and `struct fcp_srr`.

Macros define process login service parameter bits, task attributes, task management flags, command flags for read/write and additional CDB length, response flags for residual/sense/response info and bidirectional status, and FCP feature bits. `enum fcp_resp_rsp_codes` defines task management and parameter mismatch response-info codes.

## Control Flow
SCSI-over-FC initiators build `fcp_cmnd` IUs from SCSI commands, set read/write flags and transfer length, and send them through FC exchanges. Targets may respond with transfer-ready, data, and `fcp_resp` IUs. Response parsing checks flags to decide whether residual, sense length, response info, or bidirectional residual fields follow.

## Dependencies
The header depends on `scsi/scsi.h` for `struct scsi_lun` and SCSI CDB sizing. It uses big-endian types for wire fields and packed assumptions through structure layout constants.

## Integration Points
`libfc.h` embeds `struct fcp_cmnd` in `struct fc_fcp_pkt` and exposes SCSI queue/error handlers for FCP. `fc_frame.h` includes this header for frame payload interpretation. FC name server and PRLI flows use FCP feature bits to advertise initiator/target roles.

## Risks
The response format has tolerated legacy deviations, so parsers must handle missing extension fields when flags are clear. Command flag bits combine additional CDB length with read/write direction; incorrect masking can corrupt command interpretation. Endian conversion is required for all multi-byte wire fields.

## Test/Build Signals
Build signals include expected length checks in consumers and successful embedding in libfc FCP packets. Runtime signals include correct SCSI command execution, residual/sense parsing, task management responses, SRR recovery behavior, and interoperability with targets using 16-byte or 32-byte CDBs.
