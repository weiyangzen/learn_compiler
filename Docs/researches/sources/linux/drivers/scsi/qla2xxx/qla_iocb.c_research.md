# Research: sources/linux/drivers/scsi/qla2xxx/qla_iocb.c

## Purpose

`qla_iocb.c` builds and submits IOCBs for the qla2xxx Fibre Channel driver. It covers normal SCSI command submission for older 2xxx, 24xx/FWI2, 82xx, multiqueue, DIF/DIX protection, long-CDB Type 6 commands, bidirectional BSG commands, markers, login/logout/ADISC/PRLI/PRLO, ELS and CT pass-through, mailbox IOCBs, aborts, notify acknowledgements, NVMe LS requests, VP control, and security-association update/replace commands. The file is the driver’s central translation layer from Linux SCSI/FC/NVMe request objects into firmware request-queue entries and continuation descriptors.

## Important APIs/Data Structures

IOCB sizing and continuation helpers include `qla2x00_calc_iocbs_32()`, `qla2x00_calc_iocbs_64()`, `qla2x00_prep_cont_type0_iocb()`, and `qla2x00_prep_cont_type1_iocb()`. They encode firmware layout limits for 32-bit DSDs, 64-bit DSDs, and continuation entries while advancing request ring pointers.

SCSI DSD builders include `qla2x00_build_scsi_iocbs_32()`, `qla2x00_build_scsi_iocbs_64()`, `qla24xx_build_scsi_iocbs()`, and `qla24xx_build_scsi_type_6_iocbs()`. They populate Command Type 2, Type 3, Type 7, and Type 6 request entries from Linux scatterlists.

Submission entry points include `qla2x00_start_scsi()`, `qla24xx_start_scsi()`, `qla24xx_dif_start_scsi()`, `qla2xxx_dif_start_scsi_mq()`, `qla82xx_start_scsi()`, and `qla_start_scsi_type6()`. The internal `qla2xxx_start_scsi_mq()` handles the multiqueue non-DIF path.

Protection helpers include `qla24xx_configure_prot_mode()`, `struct fw_dif_context`, `qla24xx_set_t10dif_tags()`, `qla24xx_get_one_block_sg()`, `qla24xx_walk_and_build_sglist_no_difb()`, `qla24xx_walk_and_build_sglist()`, `qla24xx_walk_and_build_prot_sglist()`, and `qla24xx_build_scsi_crc_2_iocbs()`. These construct CRC context IOCBs, DIF/DIX data and protection DSD lists, and optional DIF bundling buffers.

Generic IOCB allocation and dispatch uses `__qla2x00_alloc_iocbs()`, `qla2x00_alloc_iocbs_ready()`, `qla2x00_alloc_iocbs()`, `qla_get_iocbs_resource()`, and `qla2x00_start_sp()`. These functions reserve request queue space, assign handles, account firmware resources, select an SRB-type-specific builder, start timers, and ring the firmware doorbell.

Control-plane IOCB builders include `qla24xx_login_iocb()`, `qla2x00_login_iocb()`, `qla24xx_logout_iocb()`, `qla2x00_logout_iocb()`, `qla24xx_adisc_iocb()`, `qla2x00_adisc_iocb()`, `qla24xx_prli_iocb()`, `qla24xx_prlo_iocb()`, `qla24xx_tm_iocb()`, `qla24xx_abort_iocb()`, `qla2x00_mb_iocb()`, `qla2x00_ctpthru_cmd_iocb()`, `qla2x00_send_notify_ack_iocb()`, `qla_nvme_ls()`, `qla25xx_ctrlvp_iocb()`, and `qla_marker_iocb()`.

Asynchronous lifecycle helpers include `qla2x00_async_done()`, `qla2x00_sp_release()`, `qla2x00_init_async_sp()`, ELS direct-command timeout/free/done handlers, and `qla24xx_els_dcmd_iocb()` / `qla24xx_els_dcmd2_iocb()`.

Key data structures are `srb_t`, `struct srb_iocb`, `struct scsi_cmnd`, `struct qla_qpair`, `struct req_que`, `struct rsp_que`, `fc_port_t`, `struct qla_hw_data`, firmware command entries such as `cmd_entry_t`, `struct cmd_type_7`, `struct cmd_type_6`, `struct cmd_type_crc_2`, `cont_a64_entry_t`, `struct dsd64`, `struct dsd_dma`, `struct crc_context`, BSG payloads, and ELS/CT/NVMe-specific IOCB layouts.

## Control Flow

Normal SCSI submission follows a common pattern. The start function checks for EDIF redirection or marker requirements, takes the hardware or qpair lock, allocates an outstanding command handle, DMA-maps the SCSI scatterlist, computes required IOCBs, accounts firmware resources where applicable, refreshes request queue free space from the firmware out pointer if needed, writes the command entry, fills target identity and LUN fields, copies and byte-swaps the CDB where required, builds data DSDs and continuation entries, records the handle in `req->outstanding_cmds`, advances `req->ring_index`, marks DMA validity on the SRB, writes the request queue in pointer, optionally processes pending responses, and drops the lock.

The 2xxx legacy path uses Command Type 2 or Type 3 builders selected through `ha->isp_ops`, 16-bit or older register access, and global queue zero. The 24xx/FWI2 path uses Command Type 7, VP index, NPORT ID, FCP-swapped LUN/CDB fields, `make_handle(req->id, handle)`, and resource accounting. The multiqueue path is similar to 24xx but locks `qpair->qp_lock` and uses the SRB’s qpair request and response queues. The 82xx path either emits Type 7 commands or shifts large DSD workloads into Type 6 DSD-chain commands, then rings a Nexus-style doorbell with write/read verification when configured.

DIF/DIX submission first redirects normal non-protection commands to the regular path or long-CDB Type 6 path. For protected commands it DMA-maps both data and protection scatterlists, recomputes segment counts for insert/strip operations on protection intervals, configures firmware protection options, allocates a CRC context, writes FCP command metadata into that context, builds data and protection DSD lists, sets CRC context addresses on the command IOCB, and submits a single CRC Type 2 request entry.

Type 6 long-CDB submission preallocates DSD-chain entries from `qpair->dsd_list`, allocates an FCP_CMND DMA buffer, validates CDB length alignment and maximum size, places the FCP command IU in DMA memory, writes a Type 6 command that points to the FCP_CMND and chained DSD lists, and submits one request entry while still charging firmware IOCB resources for the firmware-expanded DSD representation.

Generic control SRB submission through `qla2x00_start_sp()` first reserves firmware IOCB/exchange resources according to SRB type, allocates one or more request entries with `qla2x00_alloc_iocbs_ready()`, dispatches to the correct builder in a large `switch`, starts the async timer if requested, executes a write memory barrier, and rings the request queue with `qla2x00_start_iocbs()`. Failure releases any resources charged before queueing.

## Dependencies

The file includes `qla_def.h`, `qla_target.h`, Linux block and delay headers, and SCSI tag-queue definitions. It depends heavily on the qla2xxx firmware layout headers for IOCB structures, entry type constants, control flags, mailbox opcodes, login/logout flags, protection option bits, EDIF/NVMe constants, and hardware family tests.

Kernel dependencies include DMA mapping APIs, DMA pools, mempools, scatterlist walking, SCSI protection metadata APIs, SCSI LUN conversion, timers, completions, krefs, spinlocks, MMIO register access, byte-order helpers, BSG request payloads, and workqueue/event helpers.

Driver-internal dependencies include `qla2x00_marker()`, `qla2x00_start_iocbs()`, response queue processors, EDIF start paths, qlafx00-specific builders, NVMe abort options, target-session invalidation, login completion handlers, DPC wakeups, firmware resource helpers from `qla_inline.h`, and operation tables in `ha->isp_ops`.

## Integration Points

The SCSI midlayer reaches this file through queuecommand paths that create and initialize `srb_t` objects and set `sp->qpair`, `sp->fcport`, and `sp->vha`. Completion handling integrates through `req->outstanding_cmds[handle]`, `cmd->host_scribble`, SRB flags such as `SRB_DMA_VALID`, `SRB_CRC_PROT_DMA_VALID`, `SRB_FCP_CMND_DMA_VALID`, and response queue processing.

Fabric discovery and session management use the login, PRLI, ADISC, logout, PRLO, ELS direct-command, and notify-ack builders. BSG user requests integrate through the ELS and CT IOCB builders, including request and reply payload scatterlists. Target-mode and pure ELS paths use `qla_els_pt_iocb()` and notify acknowledgements. NVMe over Fibre Channel uses `qla_nvme_ls()` and queue-pair mapping established elsewhere.

Firmware-resource accounting integrates with `qla_get_fw_resources()` and `qla_put_fw_resources()` from `qla_inline.h`. Hardware-family integration is spread across request-ring doorbell writes for legacy ISP, FWI2, QLAFX00, 83xx, 82xx/P3P, 27xx, 28xx, and multiqueue adapters.

## Risks

Queueing-error cleanup is intentionally split across layers. Some paths immediately unmap `scsi_cmnd` DMA and free FCP command buffers, while DIF paths comment that cleanup is performed by the caller after partial setup. Any change to where an SRB becomes visible in `outstanding_cmds`, when flags are set, or who owns CRC/DSD cleanup can introduce double-free, leak, or stale-handle bugs.

Request-ring accounting is fragile. Builders such as continuation IOCB preparation advance `req->ring_index` and `req->ring_ptr` while the caller also maintains `req->cnt` and final doorbell writes. Incorrect `req_cnt`, DSD count, or continuation allocation can corrupt the firmware ring or overwrite in-flight entries.

The code relies on callers holding either `ha->hardware_lock` or `qpair->qp_lock`. Several helper comments state the lock assumption rather than enforcing it. Calling generic allocators or builders without the expected lock can race handle allocation, outstanding command slots, resource counters, and ring pointers.

DIF/DIX handling has high complexity around protection interval splitting, bundling, local DMA buffers for page-boundary cases, and operation-specific byte-count adjustments. Sector size, protection scatterlist count, or operation mismatch can produce bad firmware byte counts or invalid DSD chains.

Long-CDB Type 6 paths require CDB lengths greater than sixteen bytes to be four-byte aligned and bounded by `QLA_CDB_BUF_SIZE`. The 82xx and generic Type 6 paths have similar but not identical validation and cleanup logic, so fixes must be applied carefully to both if the behavior is intended to stay aligned.

Hardware-family branches choose different register widths, queue-out sources, and doorbell mechanisms. A new adapter capability flag or queue mode can break only one branch while leaving common tests green.

## Test/Build Signals

Compile-time signals include successful qla2xxx builds with SCSI initiator, target-mode support, BSG, NVMe, EDIF, DIF/DIX, multiqueue, and hardware-family options enabled. Structure layout drift in firmware IOCB definitions will surface here as field or type errors.

Runtime success signals include commands receiving unique handles, `req->cnt` staying positive, response queues completing SRBs by handle, SCSI DMA flags being cleared by completion cleanup, and qpair command counters increasing on successful submission. Failure signals include `QLA_FUNCTION_FAILED`, `QLA_INTERFACE_ERROR`, `-EAGAIN`, `EXT_STATUS_BUSY`, no-room logs for outstanding command arrays, firmware resource `-ENOSPC`, and qla logs for allocation failures.

Protection-path test signals should include read/write insert, strip, pass, and normal operations with varying sector sizes and scatterlist fragmentation, especially page-boundary cases that trigger DIF local DMA bundling. Long-CDB and Type 6 coverage should include commands over sixteen bytes, non-multiple-of-four rejection, and large scatterlists that consume chained DSD lists. Control-plane coverage should include login/logout/ADISC/PRLI/PRLO, ELS PLOGI/LOGO timeout and completion, CT pass-through, TMF, abort, marker, NVMe LS, and bidirectional BSG submission.
