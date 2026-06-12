# Research: sources/linux/drivers/scsi/csiostor/csio_scsi.c

## Purpose
`csio_scsi.c` implements the Chelsio `csiostor` FCoE SCSI midlayer integration. It accepts Linux SCSI commands, maps them into firmware SCSI work requests, tracks each command with a `csio_ioreq` state machine, handles completions and task management, exposes host sysfs controls, and owns SCSI-module allocation and teardown.

## Important APIs/Data Structures
- Module parameters/global tunables include `csio_scsi_eqsize`, `csio_scsi_iqlen`, `csio_scsi_ioreqs`, `csio_lun_qdepth`, scan timeouts, and the internal `csio_ddp_descs`.
- The request state handlers are `csio_scsis_uninit`, `csio_scsis_io_active`, `csio_scsis_tm_active`, `csio_scsis_aborting`, `csio_scsis_closing`, and `csio_scsis_shost_cmpl_await`.
- WR builders create `fw_scsi_cmd_wr`, `fw_scsi_read_wr`, `fw_scsi_write_wr`, and `fw_scsi_abrt_cls_wr` payloads with `fcp_cmnd`, response DMA, and optional DSGL entries.
- SCSI entry points are supplied through `csio_fcoe_shost_template` and `csio_fcoe_shost_vport_template`: `queuecommand`, abort, LUN reset, device init/config/destroy, scan completion, and FC timeout handling.
- Sysfs attributes expose `hw_state`, `device_reset`, `disable_port`, `dbg_level`, and vport `num_reg_rnodes`.

## Control Flow
Normal I/O begins in `csio_queuecommand()`: it checks FC remote-port readiness and hardware readiness, maps the SCSI SG list, obtains an ioreq from the SCSI module freelist, fills lnode/rnode/queue/direction/callback metadata, and posts `CSIO_SCSIE_START_IO`. The uninit state selects command, read, or write WR construction. Read requests call `csio_setup_ddp()` first, using original SG entries when page alignment allows direct placement and internal DDP buffers plus a later copy when alignment is unsuitable.

After a WR is placed with `csio_wr_get()`, the request moves to active state, is linked on `scsim->active_q`, and `csio_wr_issue()` rings the egress queue doorbell. `csio_scsi_cmpl_handler()` parses SCSI completions from ingress CPL messages, recovers the ioreq from the firmware cookie, stores `wr_status`, and returns the request to the caller for state-machine completion and callback queueing.

Completion callback `csio_scsi_cbfn()` returns success directly when firmware reports `FW_SUCCESS`; otherwise `csio_scsi_err_handler()` maps firmware status/FCP response details into Linux SCSI result bytes, sense data, residuals, retry/requeue decisions, and statistics. Abort and close flow through `csio_do_abrt_cls()` and the aborting/closing states, with explicit handling for races where the original I/O completion crosses the abort/close response. LUN reset issues a task-management command, waits by polling `csio_scsi_cmnd(ioreq)`, then gathers matching active LUN I/Os and aborts them.

## Dependencies
- Linux SCSI and FC transport APIs: `scsi_cmnd`, `Scsi_Host`, `scsi_dma_map/unmap`, `scsi_done`, `fc_remote_port_chkready`, `fc_block_scsi_eh`, `fc_eh_timed_out`, and FCP structures.
- Local driver modules: `csio_hw`, `csio_lnode`, `csio_rnode`, `csio_wr`, `csio_init`, state-machine helpers, stats macros, DMA pools, and hardware locking.
- Firmware wire definitions from `t4fw_api_stor.h` and common firmware status/opcode definitions.

## Integration Points
- Called by the SCSI midlayer through the exported host templates.
- Uses WR module APIs to allocate queue slots, copy split WRs, and ring egress queues.
- Completion processing is intended to be called from the driver's ingress interrupt/poll path while holding the hardware lock.
- Rnode integration matters for I-T nexus loss: non-success completions can be parked on `rn->host_cmpl_q` until remote-device loss is reported upward.
- Lnode/sysfs integration allows device reset, port disable, debug level changes, and scan timeout coordination.

## Risks
- Many paths require `hw->lock` or `freelist_lock`; incorrect lock ordering would corrupt active/free lists or expose stale `scsi_cmnd` references.
- Abort/close completion races are intentionally tolerated but subtle; missed `csio_scsi_cmnd(ioreq) = NULL` updates can cause double completion or timeout misclassification.
- DDP fallback copies from internal buffers to SCSI SGs with `kmap_atomic`; length, offset, or alignment mistakes can corrupt data.
- `csio_store_dbg_level()` returns `-EINVAL` when `sscanf()` succeeds, which looks suspicious and may make the writable debug attribute unusable.
- Cleanup code walks and mutates lists while temporarily dropping locks for callbacks; stale upper-layer command pointers are only guarded by local checks.

## Test/Build Signals
- Build coverage requires `csiostor` with SCSI FC transport headers and the local WR/firmware headers.
- Runtime signals include successful queuecommand submission, active/free ioreq stats balancing, `n_tot_success`, abort/LUN reset counters, and absence of invalid CPL/SCSI opcode counters.
- Error-path validation should cover DMA map failure, SG count above `CSIO_SCSI_MAX_SGE`, unaligned read DDP fallback, abort races, LUN reset success/failure, and I-T nexus loss ordering.
