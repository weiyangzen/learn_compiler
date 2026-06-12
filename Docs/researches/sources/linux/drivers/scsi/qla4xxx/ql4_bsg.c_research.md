# Research: sources/linux/drivers/scsi/qla4xxx/ql4_bsg.c

## Purpose
This file handles qla4xxx vendor-specific iSCSI BSG requests. It provides user-triggered flash, NVRAM, ACB, factory-default, and diagnostic mailbox operations through the SCSI/iSCSI BSG interface.

## Important APIs/data structures
The public entry points are `qla4xxx_bsg_request()` and `qla4xxx_process_vendor_specific()`. Internal handlers implement `QLISCSI_VND_READ_FLASH`, `UPDATE_FLASH`, `GET_ACB_STATE`, `READ_NVRAM`, `UPDATE_NVRAM`, `RESTORE_DEFAULTS`, `GET_ACB`, and `DIAG_TEST`. The code uses `iscsi_bsg_request`, `iscsi_bsg_reply`, BSG scatterlists, coherent DMA buffers, mailbox command/status arrays, and qla4xxx adapter state.

## Control flow
`qla4xxx_bsg_request()` accepts only `ISCSI_BSG_HST_VENDOR`, then dispatches on `vendor_cmd[0]`. Data-transfer commands validate PCI/reset state and adapter family, allocate coherent DMA memory, copy from or to BSG scatterlists, call mailbox/flash/NVRAM helpers, set SCSI-style result codes, and complete the job. Diagnostic commands copy mailbox registers from vendor data and either execute generic mailbox diagnostics or 83xx loopback setup, mailbox execution, and restoration.

## Dependencies
The file depends on `ql4_def.h`, `ql4_glbl.h`, `ql4_bsg.h`, SCSI BSG/iSCSI BSG APIs, PCI channel state, qla4xxx mailbox helpers, flash/NVRAM/ACB helpers, 83xx port configuration helpers, completions, and qla debug/logging macros.

## Integration points
The qla4xxx SCSI host BSG callback routes user requests here. Flash and NVRAM operations integrate with adapter mailbox commands and `ha->flash_state`. ACB state and ACB reads expose firmware network configuration. Diagnostic loopback integrates with ISP83xx IDC completion and link-up notifications and sets or clears loopback-related adapter state.

## Risks
Vendor commands can update flash/NVRAM, so reset-state checks, adapter family checks, bounds checks, and payload length validation are critical. `ha->flash_state` is a simple state flag and must remain consistent on every exit path. Diagnostic mailbox commands trust caller-provided register values. Loopback diagnostics alter port configuration and must restore DCBX and loopback bits even when mailbox execution times out or fails.

## Test/build signals
Build signals include successful qla4xxx BSG linkage. Runtime tests should cover unsupported msgcodes, each vendor command, PCI-offline and reset-active rejection, NVRAM bounds failures, flash concurrent-operation rejection, scatterlist copy lengths, BSG completion result codes, and 83xx loopback pre/post restoration with IDC/link completion timeouts.
