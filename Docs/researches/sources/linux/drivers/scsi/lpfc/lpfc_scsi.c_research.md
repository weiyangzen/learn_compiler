# Research: sources/linux/drivers/scsi/lpfc/lpfc_scsi.c

## Purpose

`lpfc_scsi.c` is the LPFC Fibre Channel driver's SCSI/FCP execution layer. It implements the Linux SCSI host template entry points, translates `struct scsi_cmnd` requests into LPFC IOCBs or SLI4 WQEs, maps command data and T10 protection buffers for DMA, processes FCP completions, and drives SCSI error recovery through abort, LUN reset, target reset, and host reset handlers.

The file also owns SCSI I/O buffer lifecycle policy for SLI3 and SLI4 adapters, queue-depth ramp-down on resource pressure, CMF congestion-accounting hooks, polling support for the FCP ring, VMID tagging, and OAS/FOF LUN bookkeeping.

## Important APIs/Data Structures

- `lpfc_queuecommand()` is the main `scsi_host_template.queuecommand` implementation. It validates target readiness, allocates an `lpfc_io_buf`, prepares FCP command state, maps DMA, optionally attaches VMID/OAS metadata, and issues the I/O through `lpfc_sli_issue_fcp_io()`.
- `lpfc_scsi_api_table_setup()` installs SLI-generation-specific function pointers in `struct lpfc_hba`: SLI3 uses IOCB/BPL helpers such as `lpfc_scsi_prep_dma_buf_s3()`, while SLI4 uses WQE/SGL helpers such as `lpfc_scsi_prep_dma_buf_s4()`.
- `lpfc_io_buf` is the central per-I/O carrier. This file uses it to connect a SCSI command, FCP command/response buffers, DMA SGL/BPL memory, current IOCB/WQE, node/rport references, segment counts, completion status, wait queues, hardware queue identity, and flags such as `LPFC_SBUF_XBUSY`.
- `struct fcp_cmnd`, `struct fcp_cmnd32`, and `struct fcp_rsp` are filled and interpreted as the FCP wire command and response payloads.
- `lpfc_rport_data_from_scsi_device()` hides the difference between normal `sdev->hostdata` storage and FOF/OAS `struct lpfc_device_data` storage.
- `lpfc_fcp_io_cmd_wqe_cmpl()` and `lpfc_scsi_cmd_iocb_cmpl()` are the completion handlers for SLI4 WQE and IOCB-style completions.
- `lpfc_abort_handler()`, `lpfc_device_reset_handler()`, `lpfc_target_reset_handler()`, and `lpfc_host_reset_handler()` implement SCSI error-handling callbacks.
- `lpfc_template`, `lpfc_vport_template`, and `lpfc_template_nvme` publish the SCSI host interfaces exposed by the driver.

## Control Flow

Normal I/O begins in `lpfc_queuecommand()`. The routine obtains the LPFC vport/HBA from `shost->hostdata`, fetches remote-port data from the SCSI device, checks `fc_remote_port_chkready()`, rejects protected commands if BlockGuard support is unavailable, applies CMF admission control for reads, enforces target queue-depth limits, and allocates an `lpfc_io_buf`.

Command preparation is split into three layers. `lpfc_scsi_prep_cmnd()` writes the FCP LUN, CDB, queue tag, and task-management bits. `lpfc_scsi_prep_cmnd_buf_s3()` or `_s4()` fills the IOCB/WQE fields that depend on transfer direction, RPI, class, timeout, request tag, XRI, and first-burst negotiation. Finally `lpfc_scsi_prep_dma_buf_s3()` or `_s4()` maps the SCSI scatterlist and builds SLI3 BDE/BPL entries or SLI4 SGE/SGL entries.

Protected I/O follows the same outer path but uses `lpfc_bg_scsi_prep_dma_buf_s3()` or `_s4()`. These helpers classify the protection operation with `lpfc_prot_group_type()`, map protection scatterlists when needed, choose BlockGuard opcodes with `lpfc_sc_to_bg_opcodes()`, build PDE5/PDE6/PDE7 descriptors for SLI3 or DISEED/DIF/data SGEs for SLI4, and adjust the FCP data length with `lpfc_bg_scsi_adjust_dl()`.

After DMA preparation, `queuecommand` optionally adds VMID information from block-cgroup app IDs and sets OAS priority bits for OAS-enabled LUNs. It then issues the request with `lpfc_sli_issue_fcp_io()`. On issue failure, the unwind path unmaps DMA, decrements request counters, releases the buffer, and returns the appropriate midlayer busy code.

Completion dispatch is split by command format. `lpfc_fcp_io_cmd_wqe_cmpl()` handles SLI4 CQEs; `lpfc_scsi_cmd_iocb_cmpl()` handles IOCB completions. Both decode adapter status, call `lpfc_handle_fcp_err()` for FCP response failures, parse BlockGuard errors with `lpfc_parse_bg_err()` for DIF failures, unmap DMA, update CMF/debug timing, invoke `scsi_done()`, wake abort waiters, and release the `lpfc_io_buf`.

Error recovery enters through the SCSI EH callbacks. `lpfc_abort_handler()` validates that the I/O is still active, issues an abort by iotag, waits for completion, and reports success or failure. Device and target reset handlers send FCP task-management commands with `lpfc_send_taskmgmt()`, post FC vendor events, and flush orphaned contexts with `lpfc_reset_flush_io_context()`. Host reset takes the adapter offline, restarts the board/chipset as needed, brings it online, and unblocks management I/O.

## Dependencies

This file depends heavily on Linux SCSI midlayer APIs (`scsi_cmnd`, `scsi_device`, `Scsi_Host`, `scsi_done()`, queue-depth helpers, EH callbacks, protection-information helpers), FC transport APIs (`fc_rport`, `fc_remote_port_chkready()`, `fc_block_rport()`, vendor events), DMA scatterlist APIs, kernel timer/workqueue/list/spinlock primitives, blk-cgroup FC app ID support, and T10 DIF checksum helpers.

LPFC-local dependencies include HBA/vport/node data structures, SLI3 IOCB and SLI4 WQE/CQE definitions, hardware queue pools, XRI/SGL allocation helpers, logging macros, discovery state, CMF congestion accounting state, VMID support, OAS data lists, RRQ handling, and adapter reset/offline/online functions. These dependencies are pulled through the LPFC headers included at the top of the file.

## Integration Points

- SCSI midlayer: `lpfc_template` and `lpfc_vport_template` expose queueing, device lifecycle, queue-depth, scan, and EH operations.
- FC transport: remote-port readiness and devloss behavior gate normal I/O and recovery.
- SLI layer: prepared IOCBs/WQEs are submitted through LPFC SLI issue functions and completed by LPFC completion callbacks.
- DMA subsystem: every mapped SCSI/protection scatterlist is balanced by `lpfc_scsi_unprep_dma_buf()` on completion or error unwind.
- Worker/event path: queue-rampdown, fabric busy, check condition, read-check, and SCSI reset events are posted to worker/vendor-event mechanisms.
- VMID and blk-cgroup: when VMID is enabled, `blkcg_get_fc_appid()` can provide an application ID that is converted into an LPFC VMID tag.
- OAS/FOF: `lpfc_device_data` records per-vport/target/LUN availability, priority, and OAS enablement, and SLI4 WQEs are marked with OAS priority fields for enabled LUNs.

## Risks

- Completion/abort races are subtle. The file relies on `lpfc_io_buf::buf_lock`, `pCmd` nulling, `LPFC_DRIVER_ABORTED`, wait queues, and TX completion queue flags to avoid double completion or premature reuse.
- DMA mapping error paths must preserve exact unmap balance for both data and protection scatterlists. The protected I/O paths have multiple partial-failure exits where segment counters decide cleanup.
- DIF/BlockGuard construction is sensitive to protection operation, checksum type, 4K DIF-boundary splitting, reference-tag progression, SGE/BDE limits, and expanded SGL availability.
- Queue-depth and CMF throttling share state with target/node counters and per-CPU congestion stats; missed decrement or cleanup paths can lead to persistent busy responses or blocked queues.
- SLI3 and SLI4 behavior is selected by function pointers and different data formats. Changes to shared wrappers must preserve both generations.
- OAS changes require correct locking on `phba->devicelock` and careful lifetime handling because `sdev->hostdata` can be either rport data or `lpfc_device_data`.

## Test/Build Signals

Build signals include successful compilation of the LPFC driver with SCSI, FC transport, DMA, blk-cgroup FC app ID, and optional `CONFIG_SCSI_LPFC_DEBUG_FS` paths. Important compile coverage should include both SLI3 and SLI4 helper references, protected and unprotected I/O paths, and OAS/FOF conditionals.

Runtime signals include successful SCSI device discovery through `sdev_init`/`sdev_configure`, normal read/write completion with `DID_OK`, balanced DMA unmaps under stress, correct `SCSI_MLQUEUE_HOST_BUSY` or target-busy returns during resource pressure, proper queue-depth ramp-down after buffer exhaustion, and clean SCSI EH outcomes for abort, LUN reset, target reset, and host reset.

Protection-specific signals include exercising `SCSI_PROT_*` operations for read/write insert, strip, and pass modes; verifying guard/ref/app tag sense data on injected or hardware-reported errors; and ensuring no protected command is accepted when BlockGuard is not registered. SLI4-specific signals include XRI-abort handling, exchange-busy delayed release, expanded SGL allocation, and hardware queue statistics changes.
