# Research: sources/linux/drivers/scsi/snic/snic_scsi.c

## Purpose
This file implements the SCSI command path and error-recovery logic for `snic`. It queues SCSI CDBs to firmware, maps firmware completions back to SCSI results, handles task management completions, implements abort/device-reset/host-reset handlers, drains firmware completion queues, and performs shutdown/target cleanup of outstanding commands.

## Important APIs/Data Structures
Key exported APIs are `snic_queuecommand()`, `snic_abort_cmd()`, `snic_device_reset()`, `snic_host_reset()`, `snic_reset()`, `snic_shutdown_scsi_cleanup()`, `snic_tgt_scsi_abort_io()`, and `snic_fwcq_cmpl_handler()`. Important local concepts are `snic_cmd_tag(sc)`, hashed `io_req_lock[]`, `CMD_STATE/CMD_FLAGS/CMD_SP`, `struct snic_req_info`, `struct snic_icmnd_cmpl`, `struct snic_itmf_cmpl`, and special tag bits `SNIC_TAG_ABORT`, `SNIC_TAG_DEV_RST`, and `SNIC_TAG_IOCTL_DEV_RST`.

## Control Flow
`snic_queuecommand()` validates target readiness and adapter state, then `snic_issue_scsi_req()` allocates request state, maps SGs and sense buffer, initializes an ICMND request, and posts it. Firmware completions enter through `snic_fwcq_cmpl_handler()`, which services firmware CQs with `vnic_cq_fw_service()` and dispatches by `fwreq->hdr.type`. ICMND completions locate the SCSI command by tag, update command state/result/residuals, release DMA/request resources, update stats, and call `scsi_done()`. ITMF completions update abort or LUN reset state and complete waiters. Error handlers issue abort or LUN-reset task-management requests, wait for completions with fixed timeouts, and clean pending requests when reset succeeds or fails.

## Dependencies
The file depends on `snic_io.c` for request allocation/freeing and WQ posting, `snic_res.h` for firmware request initialization, `snic_disc.h` for target readiness and target cleanup, `vnic_cq_fw.h` for firmware CQ service, and SCSI mid-layer APIs for tagged command lookup, DMA mapping, queue-depth tracking, and error handling.

## Integration Points
`snic_main.c` wires this file into the SCSI host template and calls shutdown cleanup during remove. `snic_isr.c` calls `snic_fwcq_cmpl_handler()` from the IO-completion MSI-X handler. Discovery target deletion calls `snic_tgt_scsi_abort_io()` to terminate outstanding target I/O.

## Risks
The file is concurrency-heavy: completions, SCSI EH threads, target deletion, host reset, and remove all manipulate `CMD_SP`, request state, and DMA mappings under hashed locks. The source excerpt contains visible truncation-like or misplaced text around `snic_issue_scsi_req()`/completion sections in this subset, so full compilation should be treated as a primary signal. Several paths rely on firmware sending ITMF/HBA reset completions or cleanup code synthesizing completions when firmware does not.

## Test/Build Signals
Build coverage is essential because this is the largest and most syntax-sensitive file in the group. Runtime signals include normal read/write I/O completion, residual handling, SCSI check-condition propagation, abort success/failure, LUN reset on abort failure, host reset cleanup, target deletion while I/O is pending, and no DMA/request leaks under error recovery.
