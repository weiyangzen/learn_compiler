# Research: sources/linux/drivers/scsi/fnic/fnic_scsi.c

## Purpose

`fnic_scsi.c` implements the fnic SCSI command path and error handling: queueing SCSI commands to firmware copy WQs, processing firmware completions, aborting commands, resetting LUNs/hosts, cleaning outstanding I/O during firmware reset/unload, and maintaining I/O statistics.

## Important APIs/Data Structures

- State/status helpers map fnic adapter states, `enum fnic_ioreq_state`, and FCPIO statuses to strings for logs.
- `fnic_queuecommand()` is the SCSI `queuecommand` implementation.
- `fnic_wq_copy_cmpl_handler()` services copy-WQ completion CQs and dispatches to FCPIO completion handlers.
- `fnic_fcpio_icmnd_cmpl_handler()` completes normal SCSI commands.
- `fnic_fcpio_itmf_cmpl_handler()` completes aborts, terminates, and device resets.
- `fnic_fcpio_flogi_reg_cmpl_handler()` and `fnic_fcpio_fw_reset_cmpl_handler()` complete firmware control requests used by FCS/FDLS.
- `fnic_abort_cmd()`, `fnic_device_reset()`, and `fnic_eh_host_reset_handler()` implement SCSI error-handling callbacks.
- `fnic_cleanup_io()` and `fnic_wq_copy_cleanup_handler()` clean outstanding requests during firmware reset/removal.
- Per-copy-WQ `sw_copy_wq[hwq].io_req_table[tag]` maps blk-mq tags to `struct fnic_io_req`.

## Control Flow

Normal I/O begins in `fnic_queuecommand()`: the driver validates rport readiness, local iport readiness, and tport state; increments in-flight counters; allocates `fnic_io_req`; DMA maps data and sense buffers; selects default or max SGL storage; aligns the SGL pointer; stores the request in command private data and the per-hardware-queue table; posts an `FCPIO_ICMND_16` descriptor; updates active I/O stats; and returns to the SCSI midlayer.

Firmware completions enter through `fnic_wq_copy_cmpl_handler()` and `fnic_fcpio_cmpl_handler()`. ACK completions update firmware copy-WQ clean indexes. Command completions decode the request ID, derive hardware queue and tag, validate the table entry, translate FCPIO status and SCSI status into `sc->result`, update residuals and statistics, unlink/free `fnic_io_req`, call `scsi_done()`, and update latency buckets.

Abort handling sets command state to ABTS pending, queues an ITMF abort or abort+terminate depending on rport readiness, waits for completion, validates that the original I/O completed or was aborted, frees the request on success, and completes the SCSI command with `DID_ABORT`. LUN reset queues an ITMF LUN reset, waits for completion or link/host-reset interruption, cleans pending aborts on the LUN, frees the reset request, and waits briefly for remaining LUN I/O to drain. Host reset simulates a fabric logout/link flap and waits for iport readiness.

Firmware reset marks `FNIC_FLAGS_FWRESET`, waits for in-flight submission paths to drain, posts an `FCPIO_RESET`, and completion cleans all outstanding I/O, moves state back to Ethernet mode on success, and flushes queued FCS frames.

## Dependencies

This file depends on SCSI midlayer and blk-mq tag APIs, FC transport/rport readiness, DMA/scatterlist APIs, vNIC copy-WQ/CQ APIs, FCPIO descriptors, mempools, timers/completions, fnic FDLS tport/iport state, and stats structures.

## Integration Points

`fnic_main.c` registers these functions in `fnic_host_template` and FC transport functions, allocates `io_req_table` arrays, and creates I/O/SGL mempools. `fnic_fcs.c` calls FLOGI registration and firmware reset handlers and relies on their completions to flush queued frames. `fnic_isr.c` invokes copy-WQ completion handling from interrupts.

## Risks

Tag handling is central: the firmware request ID is the blk-mq unique tag, and completion routing depends on matching hardware queue, tag, SCSI command, and `io_req_table` entry. Several error paths must clear `fnic_priv(sc)->io_req`, table entries, completion pointers, and DMA mappings exactly once. In the FW reset flag path in `fnic_queuecommand()`, in-flight counters are not decremented before returning host busy, which is a potential accounting/stall risk visible from this file. Stack completions (`abts_done`, `dr_done`) require careful clearing to avoid late completion use-after-return. Device reset special handling for sg3utils uses `fnic_max_tag_id`, outside normal midlayer tags, and must not collide with ordinary I/O.

## Test/Build Signals

Build should cover SCSI/FC transport and blk-mq APIs. Runtime coverage should include normal read/write/control commands, queue-full and check-condition completions, firmware error statuses, high-SG commands, copy-WQ descriptor exhaustion, abort success/timeout/failure, LUN reset with pending I/O, host reset, firmware reset, adapter unload with outstanding I/O, multi-queue MSI-X operation, and stats consistency for active/completed I/O.
