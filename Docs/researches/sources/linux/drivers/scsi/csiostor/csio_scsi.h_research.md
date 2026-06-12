# Research: sources/linux/drivers/scsi/csiostor/csio_scsi.h

## Purpose
`csio_scsi.h` declares the SCSI module contract for the Chelsio FCoE driver. It defines request limits, statistics, the SCSI module object, request state-machine events, freelist helpers, state-event wrappers, and the public SCSI module APIs consumed by the rest of `csiostor`.

## Important APIs/Data Structures
- Exported host templates: `csio_fcoe_shost_template` and `csio_fcoe_shost_vport_template`.
- Tunables: queue sizing, ioreq count, scan timeout values, and default LUN queue depth.
- Limits include `CSIO_SCSI_MAX_SGE`, response/sense buffer lengths, abort/LUN-reset timeouts, and ingress queue sizing macros.
- `struct csio_scsi_stats` tracks success, readiness failures, DMA/SG errors, firmware response classes, abort/close outcomes, active/free counts, DDP usage, and invalid completion classes.
- `struct csio_scsim` owns the hardware pointer, protocol command/response sizes, ioreq freelist, DDP freelist, active queue, freelist lock, and stats.
- `enum csio_scsi_ev` defines the state-machine events: start I/O, start task management, completed, abort, aborted, close, closed, and driver cleanup.
- `struct csio_scsi_level_data` describes cleanup/filter scope: all, lnode, rnode, or LUN.
- `struct csio_cmd_priv` is per-command private storage for FCP task-management flags and cached WR status.

## Control Flow
The header wraps state-machine event posting in small inline APIs. `csio_scsi_start_io()`, `csio_scsi_start_tm()`, `csio_scsi_abort()`, and `csio_scsi_close()` post an event and return the ioreq's driver status. Completion helpers post completion-like events and append requests to a callback queue when appropriate.

Freelist control is split between raw list helpers and lock-protected helpers implemented elsewhere. Ioreqs and DDP buffers are pulled from freelists before command submission and returned after completion or cleanup. List-splice helpers return multiple entries after cleanup operations.

## Dependencies
- Linux SCSI, FC FCP, completion, spinlock, and list infrastructure.
- Local `csio_defs.h` for state-machine/list/stats macros and `csio_wr.h` for `struct csio_ioreq` and DMA buffer definitions.
- The implementation depends on `csio_scsi.c` for state handlers and SCSI host-template definitions.

## Integration Points
- Included by the SCSI implementation and other driver modules that need to initialize, cleanup, configure queues, or process completions.
- Public APIs include `csio_scsi_cmpl_handler()`, `csio_scsi_qconfig()`, `csio_scsim_init()`, `csio_scsim_exit()`, and cleanup helpers.
- The `csio_scsi_cmnd(req)` macro uses `ioreq->scratch1` to attach the Linux `scsi_cmnd` to a firmware request.

## Risks
- Inline freelist helpers assume the caller holds the correct lock where needed; misuse can corrupt the freelists or stats.
- `csio_scsi_cmnd()` is an untyped scratch-field alias, so stale or wrong pointer use is possible if lifecycle rules are violated.
- Stats are incremented directly in helpers and may drift if new paths bypass matching get/put operations.
- Event wrapper functions return `drv_status` after asynchronous state transitions; callers must understand which transitions only queued work.

## Test/Build Signals
- A successful build confirms all included kernel/SCSI headers and local WR structures are available.
- Runtime sanity should show `n_free_ioreq` returning to the configured ioreq count after idle, DDP free counts balancing, and active/task-management counters returning to zero.
- Unit-style review should verify every public cleanup path returns ioreqs and DDP buffers through the matching helper.
