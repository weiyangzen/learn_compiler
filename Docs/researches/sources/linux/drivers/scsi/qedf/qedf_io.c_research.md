# Research: sources/linux/drivers/scsi/qedf/qedf_io.c

## Purpose

`qedf_io.c` implements the QEDF SCSI/FCoE fast path and major recovery paths. It allocates and frees command resources, maps SCSI scatterlists into firmware buffer descriptors, posts SCSI and middle-path tasks, completes CQEs into SCSI results, handles warnings/errors, flushes active I/O, initiates ABTS and cleanup, executes task management functions, and converts unsolicited completions into libfc frames.

## Important APIs and Data Structures

- Command lifecycle APIs: `qedf_cmd_mgr_alloc()`, `qedf_cmd_mgr_free()`, `qedf_alloc_cmd()`, and `qedf_release_cmd()`.
- Queueing APIs: `qedf_queuecommand()` is the SCSI mid-layer entry point, and `qedf_post_io_req()` initializes and rings firmware work.
- Firmware task setup: `qedf_init_task()` builds read/write/TMF task parameters; `qedf_init_mp_req()` and `qedf_init_mp_task()` allocate and initialize middle-path buffers and tasks for ELS/TMF-style operations.
- Completion APIs: `qedf_scsi_completion()`, `qedf_scsi_done()`, `qedf_process_tmf_compl()`, `qedf_process_cleanup_compl()`, `qedf_process_abts_compl()`, and `qedf_process_unsol_compl()`.
- Recovery APIs: `qedf_process_warning_compl()`, `qedf_process_error_detect()`, `qedf_initiate_abts()`, `qedf_initiate_cleanup()`, `qedf_flush_active_ios()`, and `qedf_initiate_tmf()`.
- Low-level helpers: `qedf_map_sg()`, `qedf_build_bd_list_from_sg()`, `qedf_build_fcp_cmnd()`, `qedf_get_sqe_idx()`, `qedf_ring_doorbell()`, `qedf_parse_fcp_rsp()`, and `qedf_unmap_sg_list()`.

## Control Flow

Normal I/O begins in `qedf_queuecommand()`. The driver validates SG count, unload/stop state, MSI-X availability, rport readiness, drain/link state, session readiness, and retry-delay throttling. It allocates a `QEDF_SCSI_CMD` request, attaches the SCSI command, posts it under `fcport->rport_lock`, and returns SCSI busy codes if resources or state are not ready.

Posting maps the SCSI SG list, decides read/write/control flags, stores the command-private backpointer, validates session state, obtains an SQE and firmware task context, initializes the FCP command/task, rings the doorbell, marks the request outstanding, and optionally records I/O trace data.

Good CQE completion validates that the command is still outstanding and not in abort/cleanup, drops completions during reset flush, parses FCP response/sense/residual fields, unmaps DMA, translates status into `sc_cmd->result`, applies retry-delay timestamps for task-set-full/busy status when enabled, clears outstanding state, calls `scsi_done()`, and releases the request.

Warnings/errors either trigger tape sequence recovery through `qedf_send_rec()` or initiate ABTS. ABTS changes the command type, sets abort state, posts an abort task, and waits for a CQE or timeout. ABTS accept queues delayed RRQ; ABTS reject/error paths let cleanup return the command. Cleanup reuses the original TID, posts a cleanup task, waits for completion, optionally drains the QED function on timeout, and returns SCSI/TMF resources. TMF submission posts a task-management FCP command, waits for response, then flushes active I/O for the LUN or target.

Unsolicited CQEs index into the BDQ, allocate an `fc_frame`, copy the frame, initialize libfc metadata, queue deferred work to `qedf_io_wq`, and advances both BDQ producer registers.

## Dependencies

The file depends on spinlocks, vmalloc, SCSI command/tag helpers, DMA mapping APIs, libfc/libfcoe frame helpers, QED firmware task initialization functions, QED common drain, the `qedf.h` data model, and ELS recovery functions from `qedf_els.c`.

## Integration Points

- SCSI mid-layer integration is through `qedf_queuecommand()`, `scsi_done()`, `scsi_set_resid()`, and task-management callbacks.
- Firmware integration is through SQE doorbells, task context memory, CQE structures from `qedf_hsi.h`, QED drain, and firmware stats/BDQ rings.
- ELS recovery integration uses `qedf_send_rrq()`, `qedf_send_rec()`, `qedf_restart_rport()`, and sequence cleanup completion.
- Debug integration writes `qedf_io_log` entries consumed by `qedf_debugfs.c` and updates stats visible through debugfs.

## Risks

- Reference counting and state bits are highly interdependent. ABTS, cleanup, RRQ, timeout, flush, and normal completion can race; missed flag checks can lead to double completion or leaked requests.
- `qedf_release_cmd()` warns if a SCSI command is released without `scsi_done()`, which is a key invariant for normal I/O.
- `qedf_flush_active_ios()` scans the entire fixed command pool while live completions may occur; it uses kref guards and reset flags, but it remains a high-risk concurrency path.
- DMA map/unmap balance depends on `bd_valid` and `sc_cmd` being preserved until completion or error return.
- Doorbell writes require ordering barriers; changes around `qedf_ring_doorbell()` can break firmware visibility.
- TMF and cleanup use synchronous waits in error paths, so timeout handling and drain behavior are critical under firmware stalls.

## Test/Build Signals

- Build signals include SCSI API signatures, QED firmware helper prototypes, and CQE/task layout compatibility.
- Runtime signals include queuecommand success under load, correct SCSI result/residual/sense propagation, no active I/O counter underflow, no dirty XID reuse, balanced DMA maps, and stable behavior during abort, cleanup, LUN reset, target reset, and link-down/unload paths.
- Diagnostic signals include `fp_int`, `io_trace`, SGE counters, task-set-full/busy counters, ABTS/RRQ logs, cleanup timeout drain logs, and BDQ unsolicited frame handling.
