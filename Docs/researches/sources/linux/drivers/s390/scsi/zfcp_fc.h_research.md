# Research: sources/linux/drivers/s390/scsi/zfcp_fc.h

## Purpose

`zfcp_fc.h` defines Fibre Channel request containers, generic service WKA port state, name-server payload wrappers, and inline FCP command/response helpers for zfcp. It is the interface between SCSI commands, FC protocol objects, and FSF CT/ELS submission.

## Important APIs and Data Structures

The file defines CT sizing constants for GPN_FT scans and `ZFCP_FC_CTELS_TMO`. `struct zfcp_fc_event` and `struct zfcp_fc_events` queue FC HBAAPI events from interrupt context to workqueue context. Name-server wrappers include GID_PN, GPN_FT, GSPN_ID, and RSPN_ID request/response structs. `struct zfcp_fc_req` packages CT/ELS data, scatterlists, and command-specific payload unions.

`enum zfcp_fc_wka_status`, `struct zfcp_fc_wka_port`, and `struct zfcp_fc_wka_ports` model well-known-address generic service ports. Inline helpers `zfcp_fc_scsi_to_fcp()`, `zfcp_fc_fcp_tm()`, and `zfcp_fc_eval_fcp_rsp()` build FCP command IUs and evaluate FCP response IUs.

## Control Flow

The inline command setup converts SCSI LUNs and CDBs into FCP_CMND data, sets read/write flags from DMA direction, and accounts for DIF Type 1 protection bytes in the FCP data length. Task management setup writes the LUN and task-management flags. Response evaluation merges SCSI status into `scsi->result`, handles TMF response codes, copies sense data, sets residual counts, and marks underflow or overflow errors when the FCP response indicates a transport-level mismatch.

## Dependencies

The header depends on FC ELS, FC FCP, FC name-server, SCSI command, and task-queue definitions. It also includes `zfcp_fsf.h` for the CT/ELS FSF command container used inside `struct zfcp_fc_req`.

## Integration Points

`zfcp_fc.c` uses the request and WKA structures for discovery, ADISC, symbolic names, and BSG jobs. `zfcp_fsf.c` uses the inline FCP helpers while preparing SCSI I/O and task management requests, and uses response evaluation during FCP command completion. ERP invokes FC helpers for D_ID lookup and link tests.

## Risks

The FCP command and response layouts are protocol-sensitive. Incorrect data length calculation, especially with DIF protection, can cause hardware or target rejection. Response parsing uses variable extension areas after `struct fcp_resp_with_ext`; flag handling must match FC-FS/FCP expectations. WKA port state is shared across asynchronous FC service users and must be kept consistent with FSF open/close completions.

## Test and Build Signals

Build signals include `BUILD_BUG_ON` checks in FSF users proving FCP command and response structures fit the QTCB buffers. Runtime signals include correct SCSI status, sense data, residual handling, TMF completion status, and successful CT/ELS service requests through WKA ports. DIF-enabled I/O should validate the adjusted FCP data length and protection scatterlist handling.
