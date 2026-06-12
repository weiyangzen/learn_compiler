# Research: sources/linux/drivers/scsi/qedf/qedf_els.c

## Purpose

`qedf_els.c` implements QEDF middle-path Extended Link Service handling. It posts firmware-backed ELS requests, completes responses into callbacks or libfc frames, and implements recovery flows for RRQ, ADISC, REC, SRR, and sequence cleanup. This file is the bridge between offloaded firmware exchanges and libfc recovery semantics.

## Important APIs and Data Structures

- `qedf_initiate_els()` is the common ELS submission helper. It allocates a `QEDF_ELS` `qedf_ioreq`, initializes middle-path DMA resources, copies the ELS payload, builds the FC header, initializes a firmware middle-path task, arms an optional timer, and rings the remote-port SQ doorbell.
- `qedf_process_els_compl()` handles firmware middle-path CQEs for ELS commands, records response length, cancels timeout work, invokes the saved callback, and releases the command.
- `qedf_send_rrq()` and `qedf_rrq_compl()` release aborted exchanges after ABTS accept and RRQ completion.
- `qedf_send_adisc()` and `qedf_l2_els_compl()` forward offloaded ADISC responses back to libfc as normalized `fc_frame` objects.
- `qedf_send_rec()`, `qedf_rec_compl()`, `qedf_send_srr()`, `qedf_srr_compl()`, `qedf_initiate_seq_cleanup()`, and `qedf_process_seq_cleanup_compl()` implement tape-oriented sequence recovery.
- `qedf_restart_rport()` logs off and recreates a libfc rport when ELS timeout behavior requires a fresh login.

## Control Flow

All ELS send paths validate that the rport, link, and offloaded session are ready, allocate a callback argument, fill the relevant ELS payload, and call `qedf_initiate_els()`. Completion enters `qedf_process_els_compl()`, which ignores flush/cleanup events, drops completions while target or LUN reset flushing is active, cancels the timer, stores response length from the CQE, and dispatches to the request-specific callback.

RRQ is queued after ABTS acceptance. Its completion drops the original aborted I/O reference and releases the RRQ callback argument. ADISC completion converts the firmware response buffer and FC header into a libfc frame, restores the original libfc OXID, computes CRC metadata, and calls `fc_exch_recv()`.

REC/SRR recovery first sends REC for a timed warning. REC LS_RJT with OXID/RXID loss can requeue the SCSI command on a new exchange. REC LS_ACC decides whether SRR is immediately needed or whether firmware sequence cleanup must run first. Sequence cleanup reuses the original I/O task, then `qedf_process_seq_cleanup_compl()` sends SRR. SRR acceptance leaves the original exchange to continue; SRR rejection aborts it.

## Dependencies

The file depends on `qedf.h`, libfc frame/exchange/rport APIs, FC ELS payload structures, QEDF command allocation and firmware task initialization from `qedf_io.c`, and firmware helper routines such as `init_initiator_sequence_recovery_fcoe_task()`. It also depends on timers, krefs, spinlocks, and work/completion conventions established in `qedf_ioreq`.

## Integration Points

- `qedf_io.c` calls ELS recovery functions from warning, ABTS, timeout, and sequence-cleanup paths.
- `qedf_process_els_compl()` is a CQE dispatch target declared in `qedf.h`.
- `qedf_restart_rport()` is used by ELS timeout handling and ABTS timeout recovery.
- Libfc integration happens through `fc_remote_port_chkready()`, `fc_exch_recv()`, `fc_rport_logoff()`, `fc_rport_create()`, and `fc_rport_login()`.

## Risks

- The ELS helper comment says the caller holds a lock, but it also takes `fcport->rport_lock` internally around SQ posting; call-site locking must avoid deadlock.
- Several callbacks free `cb_arg` and manipulate original I/O references; double completion, flush races, or timeout callbacks require precise `event` checks.
- `qedf_l2_els_compl()` returns without freeing `cb_arg` in the ELS timeout ADISC case, relying on higher-level cleanup assumptions.
- Sequence recovery changes the original `io_req->cmd_type` and callback fields, so concurrent completions must honor outstanding/cleanup flags.
- `qedf_requeue_io_req()` initializes `rc` to false and never sets it true even on successful reissue, making the return value non-informative.

## Test/Build Signals

- Compile signals include FC ELS structure layouts and firmware helper prototypes.
- Runtime signals include successful ADISC responses through libfc, ABTS-accepted RRQ cleanup, REC/SRR behavior on tape REC_TOV warnings, and correct rport restart after ADISC timeout.
- Stress testing should cover target reset/LUN reset flush races, ELS timeout paths, and kref balance for original I/O plus ELS request objects.
