# Research: sources/linux/drivers/scsi/arm/acornscsi.c

## Purpose
Implements the Acorn SCSI-3 expansion-card driver around a WD33C93A SBIC plus on-board uPC71071-style DMAC buffer hardware. It provides a complete SCSI host adapter implementation: expansion-card probing, SBIC reset/setup, command queueing, SCSI phase state machine, reconnect/disconnect handling, synchronous-transfer negotiation, DMA-buffer management, abort/reset error handling, and proc-style host reporting.

## Important APIs/Data Structures
The central runtime object is `AS_Host`, defined in `acornscsi.h`, stored in `Scsi_Host->hostdata`. `acornscsi_template` exposes the driver through `queuecommand`, `eh_abort_handler`, `eh_host_reset_handler`, queue depth, scatter-gather limits, and command-private `struct arm_cmd_priv`. Hardware helpers include `sbic_arm_read`, `sbic_arm_write`, `acornscsi_sbic_issuecmd`, `dmac_read`, `dmac_write`, and `dmac_address`. Queueing uses `Queue_t` for issue/disconnected commands, `MsgQueue_t` for outgoing SCSI messages, and `arm_scsi_pointer()`/`init_SCp()` for per-command scatter-gather cursors.

## Control Flow
`acornscsi_probe()` requests expansion-card resources, maps MEMC and IOCFAST windows, allocates a SCSI host, installs `acornscsi_intr()`, initializes queues/message queues, resets the card, adds the host, and scans the bus. `acornscsi_queuecmd_lck()` initializes the command pointer state, enqueues the command, and kicks the adapter if idle. `acornscsi_kick()` chooses a pending command, claims the target/LUN busy bit, issues SBIC selection, and enters `PHASE_CONNECTING`. Interrupt flow loops in `acornscsi_intr()`: DMAC completion is serviced, SBIC status is decoded by `acornscsi_sbicintr()`, deferred DMA copies are flushed, and `INTR_NEXT_COMMAND` starts more work. The SBIC state machine handles connection, message-out, command, data-in/out, status, message-in, disconnect, reconnect, done, and aborted phases using WD33C93 status codes. Completion flows through `acornscsi_done()`, which updates result/status/message bytes, checks incomplete transfers, clears busy bits, and calls `scsi_done()`.

## Dependencies
Depends on Acorn expansion-card APIs, memory-mapped I/O, IRQ handling, Linux SCSI mid-layer headers, SCSI EH/status helpers, `scsicam`, and the local `acornscsi.h`, `msgqueue.h`, and `arm_scsi.h`. The DMA copy path depends on external assembly routines `__acornscsi_in()` and `__acornscsi_out()` for moving bytes between host memory and the card DMA RAM.

## Integration Points
The module registers an `ecard_driver` for `MANU_ACORN/PROD_ACORN_SCSI`. It integrates with the SCSI mid-layer through `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, and EH callbacks. It shares the old ARM SCSI queue/message infrastructure with other files in this directory. Runtime observability is exposed through `.show_info`, statistics counters, per-target phase logs, and module metadata.

## Risks
The driver contains a large hand-coded interrupt state machine keyed to numeric SBIC status values, so unexpected target behavior can leave commands aborted or logged as protocol errors. DMA write correction is delicate because the on-board DMA engine can run ahead of the actual SCSI bus. Synchronous transfer support is compile-time gated and message negotiation has several old compatibility branches. Debug `NO_WRITE` defaults can reject writes to most targets in this source configuration. Error handling drains queues in some reset paths without completing every removed command in place, relying on the SCSI EH context to recover.

## Test/Build Signals
Build coverage requires the Acorn expansion-card architecture, the local `queue`, `msgqueue`, `arm_scsi`, and Acorn SCSI assembly I/O objects. Runtime signals are successful IRQ registration, `scsi_add_host()`/scan success, WD33C93A enhanced reset interrupt detection, stable phase logs, successful read/write DMA movement, disconnect/reconnect operation, and abort/host reset behavior under SCSI error-handler tests.
