# Research: sources/linux/drivers/scsi/qla2xxx/qla_mbx.c

## Purpose

`qla_mbx.c` is the QLogic `qla2xxx` mailbox-command implementation and the largest firmware control surface in the selected subset. Its central job is to serialize and issue mailbox commands to adapter firmware, either through direct mailbox registers or through an asynchronous IOCB mailbox path, then translate firmware mailbox results into driver state updates and qla2xxx return codes.

The file covers firmware loading and execution, firmware capability discovery, init control block submission, port database reads, fabric login/logout, abort and task management operations, link and port diagnostics, trace controls, SFP access, flash/access-control commands, multi-queue firmware initialization, minidump template retrieval, remote register access, secure flash update, and mailbox passthrough/no-op liveness probes.

## Important APIs and Data Structures

- `qla2x00_mailbox_command()` is the direct mailbox engine. It accepts `scsi_qla_host_t *vha` and `mbx_cmd_t *mcp`, writes selected outbound mailbox registers from `mcp->mb[]` using `mcp->out_mb`, waits for completion by interrupt or polling, copies selected inbound registers based on `mcp->in_mb`, handles timeout/abort paths, and schedules ISP recovery when needed.
- `mbx_cmd_t` is the per-command contract: mailbox register words, input/output masks, timeout (`tov`), DMA buffer size, flags such as `MBX_DMA_IN`, `MBX_DMA_OUT`, and `IOCTL_CMD`, plus optional buffers.
- `struct qla_hw_data` carries hardware-wide synchronization and status used throughout this file: `hardware_lock`, `mbx_cmd_comp`, `mbx_intr_comp`, `mbx_cmd_flags`, `mailbox_out`, `mbx_count`, `mcp`, `flags.mbox_busy`, `flags.mbox_int`, firmware feature flags, DMA pools, queue maps, and PCI state.
- `scsi_qla_host_t` is the per-host/vport context. Many commands use `vha->vp_idx`, `dpc_flags`, `loop_state`, `fc_vport`, FC-NVMe flags, topology-derived identifiers, and SCSI host state.
- IOCB-backed structures include `logio_entry_24xx`, `abort_entry_24xx`, `tsk_mgmt_entry`, `vp_config_entry_24xx`, `verify_chip_entry_84xx`, and response overlays. These are allocated from `ha->s_dma_pool` or DMA-mapped caller buffers before submission through `qla2x00_issue_iocb*()`.
- `qla24xx_send_mb_cmd()` is the asynchronous mailbox-over-IOCB API for non-critical mailbox commands that can run in parallel with normal setup. It allocates an `srb_t`, fills `SRB_MB_IOCB`, waits for completion, and copies IOCB mailbox results back to the caller's `mbx_cmd_t`.
- Helper tables `mb_str[]` and `rom_cmds[]` provide mailbox-command names for logging and a whitelist of ROM/setup commands that may still be issued while abort/reset flags are active.

## Control Flow

The direct mailbox path first rejects permanent PCI failures, failed devices, disconnected/unloading states, firmware-hung P3P state, EEH busy conditions, or non-ROM commands while ISP abort/reset is pending. It then waits on `ha->mbx_cmd_comp` to serialize direct mailbox access, snapshots `ha->chip_reset`, stores `ha->mcp`, takes `hardware_lock`, sets `flags.mbox_busy`, writes outbound registers, arms `MBX_INTR_WAIT`, and triggers the host interrupt.

Completion uses two modes. Normal interrupt mode waits on `ha->mbx_intr_comp`; polling mode repeatedly calls `qla2x00_poll()` until `ha->flags.mbox_int` is set or the timeout expires. On success, `qla2x00_mailbox_command()` copies firmware-returned words from `ha->mailbox_out` into `mcp->mb[]`, compares mailbox zero with `MBS_COMMAND_COMPLETE`, clears busy state, and completes `mbx_cmd_comp` for the next direct mailbox user.

Timeout paths read diagnostic mailbox and status registers, log the command, increment hardware error counters, optionally take a firmware dump, and either schedule `ISP_ABORT_NEEDED` via `qla2xxx_wake_dpc()` or call `ha->isp_ops->abort_isp()` directly when already running in the DPC thread. Purge, chip-reset, and EEH paths exit as `QLA_ABORTED` or timeout while carefully releasing `mbox_busy` and `mbx_cmd_comp`.

Most exported mailbox APIs follow a repeated pattern: initialize a stack `mbx_cmd_t`, set command-specific mailbox words and masks, choose timeout and flags, call `qla2x00_mailbox_command()`, then parse return mailbox words or DMA buffers. Examples include firmware boot (`qla2x00_load_ram()`, `qla2x00_execute_fw()`), firmware options/version, adapter ID/topology, retry counts, firmware initialization, port database, FC-AL map, link statistics, SFP reads/writes, port speed, thermal reads, diagnostics, and remote register operations.

Operations that need IOCB semantics allocate a DMA-backed IOCB, populate it, call `qla2x00_issue_iocb_timeout()` or `qla2x00_issue_iocb()`, validate `entry_status` and completion fields, then free the DMA object. This path is used for 24xx fabric login/logout, task management functions, abort commands, VP config modification, and 84xx chip verification.

The asynchronous mailbox-over-IOCB flow in `qla24xx_send_mb_cmd()` packages mailbox words in an `srb_t`, submits it with `qla2x00_start_sp()`, waits for the per-command completion, copies inbound words, and releases the `srb_t` kref. Later helper APIs such as `qla24xx_gpdb_wait()`, `qla24xx_gidlist_wait()`, `qla24xx_res_count_wait()`, and `qla_mpipt_validate_fw()` use this path to avoid the direct mailbox serialization path for non-critical work.

## Dependencies

- The file includes `qla_def.h` and `qla_target.h`, which provide the driver types, firmware constants, mailbox masks, chip-family predicates, logging helpers, queue structures, FC port types, and target integration hooks used throughout the implementation.
- It depends heavily on Linux kernel primitives: PCI channel state checks, DMA pool/coherent allocation, completions, atomics, bit operations, spinlocks, mutex-protected state from other files, jiffies/time helpers, sleeps/delays, endian helpers, and `seq_file` output.
- Hardware register access flows through `device_reg_t`, `MAILBOX_REG()`, `ISP_QUE_REG()`, `rd_reg_*()`, and `wrt_reg_*()` abstractions.
- Recovery and event integration uses DPC flags and functions such as `qla2xxx_wake_dpc()`, `qla2xxx_dump_fw()`, `qla2x00_poll()`, `qla2x00_marker()`, async SP helpers, and chip-specific helpers for 82xx/83xx/8044/27xx/28xx behavior.
- Fibre Channel integration appears through `fc_port_t`, WWN/port-id fields, fabric login states, `fc_vport_set_state()`, and FC-NVMe/EDIF/SCM feature flags.

## Integration Points

- Firmware bring-up code calls the load, execute, version, options, resource-count, and init-firmware APIs to start adapter firmware and populate `ha`/`vha` capabilities.
- Discovery code consumes adapter ID, port database, port name, ID list, FC-AL map, login/logout, and report-ID-acquisition helpers to maintain fabric state and FC port records.
- SCSI error handling and task management call the abort target, LUN reset, target reset, command abort, marker, and async TMF paths.
- Multi-queue and qpair setup flows in the companion vport/queue code use `qla25xx_init_req_que()` and `qla25xx_init_rsp_que()` to notify firmware about new or deleted request/response queues.
- Debug, diagnostics, and management interfaces use trace enable/disable, link statistics, minidump template retrieval, DPORT diagnostics, loopback/echo tests, SFP access, thermal reads, register access, LED/beacon control, mailbox passthrough, secure flash update, and no-op firmware liveness checks.
- NPIV/vport code depends on `qla24xx_modify_vp_config()`, `qla2x00_send_change_request()`, VP index mailbox fields, and report-ID acquisition to bring vports online and update host maps.

## Risks

- `qla2x00_mailbox_command()` is a high-risk synchronization point because it mixes direct register IO, completions, polling, DPC recovery, PCI error handling, and firmware timeout handling. Missed cleanup of `mbox_busy`, `ha->mcp`, or `mbx_cmd_comp` would deadlock later mailbox users.
- Return semantics are not uniform. Several login functions intentionally map selected firmware command-error mailbox values back to `QLA_SUCCESS` so higher-level callers can interpret detailed mailbox status. Refactoring these paths without preserving caller expectations can break discovery.
- Many commands rely on chip-family predicates to choose mailbox layouts. Incorrect mask or register selection can corrupt firmware communication on only one adapter family.
- DMA lifetime and endian conversion are easy failure points: port database, link statistics, SFP, diagnostic, and IOCB paths require exact map/unmap or pool-free behavior and correct little-endian conversion.
- Timeout paths can trigger firmware dumps and ISP aborts. New calls from IOCTL or non-DPC contexts must choose `IOCTL_CMD` and timeout values carefully to avoid unwanted reset storms.
- Several functions accept caller-owned output pointers and copy mailbox words even after firmware errors. Callers must treat output as conditional unless the function documents otherwise.
- The mailbox passthrough and remote register helpers expose broad firmware-control capability. They need strict caller-side validation outside this file.

## Test and Build Signals

- This is kernel driver code, so compile coverage should come from building the `qla2xxx` driver with the relevant chip-family configuration paths enabled. Warnings around unused chip-specific branches, pointer casts, DMA address splitting, or endian conversions are meaningful.
- Runtime smoke signals include successful firmware load/execute/init, no mailbox command access timeouts, no unexpected ISP abort scheduling, stable link discovery, and successful port database queries.
- Error-injection signals should cover mailbox timeout, PCI channel offline/permanent failure, firmware hung flags, purge mailbox/chip reset races, and failed DMA allocations.
- Feature-specific validation should exercise FWI2 and legacy mailbox layouts, NPIV/vport mailbox fields, FC-NVMe/EDIF/SCM capability parsing, queue initialization, SFP reads, link statistics, trace enable/disable, and diagnostic commands.
- Logs tagged `ql_dbg_mbx`, `ql_dbg_async`, `ql_dbg_disc`, and the mailbox failure print path are the main runtime observability points for this file.
