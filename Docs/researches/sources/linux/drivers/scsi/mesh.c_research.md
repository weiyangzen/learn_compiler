# Research: sources/linux/drivers/scsi/mesh.c

## Purpose
This file implements the low-level Linux SCSI host driver for Apple's MESH controller on Power Macintosh systems. It binds to macio/Open Firmware devices, maps the MESH and DBDMA registers, queues SCSI commands from the midlayer, drives SCSI bus phases in interrupt context, performs DBDMA data movement, negotiates synchronous transfer parameters, and handles reset, shutdown, suspend, and resume.

## Important APIs/data structures
The central runtime state is `struct mesh_state`, which stores MMIO register pointers, DBDMA command storage, the owning `Scsi_Host`, request queue links, current bus and message phases, connected target, DMA counters, message buffers, and per-target state. `struct mesh_target` tracks each target's SDTR negotiation state, sync parameters, direction guess, active command, and saved data pointer. Local enums `mesh_phase`, `msg_phase`, and `sdtr_phase` define the driver's state machines.

Key entry points are `mesh_queue_lck()`/`mesh_queue()` for SCSI command submission, `do_mesh_interrupt()` and `mesh_interrupt()` for interrupt handling, `mesh_abort()` and `mesh_host_reset()` for error handling, `mesh_probe()`/`mesh_remove()` for macio lifecycle, `mesh_shutdown()` for reboot cleanup, and optional `mesh_suspend()`/`mesh_resume()` for power management. Module parameters `sync_rate`, `sync_targets`, `resel_targets`, `debug_targets`, and `init_reset_delay` tune negotiation, disconnect/reselect, diagnostics, and initial reset behavior.

## Control flow
Module initialization clamps `sync_rate`, derives `mesh_sync_period` and `mesh_sync_offset`, then registers `mesh_driver` with macio. `mesh_probe()` validates the macio resources, allocates a `Scsi_Host` using `mesh_template`, maps controller and DBDMA registers, allocates coherent DBDMA descriptors, initializes per-target async SDTR state, powers and initializes the chip with `mesh_init()`, requests the interrupt, adds the SCSI host, and scans the bus.

Commands enter through `mesh_queue_lck()`, which appends the `scsi_cmnd` to the driver's simple linked queue using `host_scribble`. If the adapter is idle, `mesh_start()` selects the next command whose target has no disconnected active request and calls `mesh_start_cmd()`. `mesh_start_cmd()` initializes command state, checks for bus/reselection races, disables reselection around arbitration, and starts arbitration or completes with a bus-busy result if the bus stays occupied.

The main phase engine is `start_phase()`, `cmd_complete()`, `phase_mismatch()`, and the interrupt handlers. `start_phase()` writes MESH sequence commands for selection, command, data, status, message-in, message-out, bus-free, and disconnect phases. `cmd_complete()` advances phases after command-done interrupts, reads status/message bytes, handles special timing for the last message-out byte and ATN deassertion, completes commands on bus-free, or restarts data chunks until `dma_count` drains. `phase_mismatch()` reads the hardware bus phase, halts DMA if needed, flushes the FIFO, updates `phase`/`msgphase`, and dispatches the next sequence.

Message processing in `handle_msgin()` handles command complete, SDTR, save/restore pointers, disconnect, reject, identify, abort, NOP, and unknown-message rejection. Reselection enters through `reselected()`, which restores a disconnected target's command and saved pointer from `tgts[]`. Data movement is prepared by `set_dma_cmds()` from the command scatterlist, then corrected and unmapped by `halt_dma()`. Completion flows through `mesh_done()`, which writes host/status/message result fields and calls `scsi_done()`.

## Dependencies
The driver depends on Linux SCSI midlayer APIs (`scsi_cmnd`, `Scsi_Host`, `scsi_done()`, result-byte helpers, DMA mapping helpers, scatterlist iteration, `scsi_add_host()`, `scsi_scan_host()`), macio/Open Firmware probing APIs, PowerMac feature calls, PCI-backed DMA allocation for macio devices, and architecture-specific DBDMA and I/O accessors. It includes `mesh.h` for the private command extension and MESH register/bit definitions.

Hardware dependencies are the MESH register block, a descriptor-based DMA controller, two macio resources, two interrupts, a valid host SCSI ID, and optional `clock-frequency` firmware property. The driver assumes an 8-target narrow SCSI bus and uses DBDMA descriptors limited to 64 KiB segments.

## Integration points
`mesh_template` is the contract with the SCSI midlayer: queueing, abort, host reset, queue depth, target ID, scatter-gather limits, max segment size, and command-private storage size. `mesh_driver` is the macio bus contract, including OF match entries for `"mesh"` and `"chrp,mesh0"`. `mesh_cmd_priv` from `mesh.h` is stored in each SCSI command through `cmd_size` and is used to preserve residual, message, and status values across the hardware sequence.

The driver integrates with platform power management through `pmac_call_feature(PMAC_FTR_MESH_ENABLE, ...)`, with reboot/shutdown through `mesh_shutdown()`, and with SCSI error recovery through `mesh_abort()` and `mesh_host_reset()`. Reselection support lets disconnected targets re-enter the state machine through the per-target `current_req` and `saved_ptr` fields.

## Risks
The phase engine is timing-sensitive and contains several workarounds for MESH arbitration/reselection races, ATN timing, sequence errors after phase mismatch, and abortive reselections. `mesh_abort()` is effectively diagnostic and returns `FAILED`, so upper-layer recovery relies on host reset. DMA setup panics for scatterlist elements at or above 64 KiB and uses a static extra buffer when a target overruns or no data buffer exists. The request queue is hand-linked through `host_scribble`, so ownership must remain under the host lock.

Synchronous negotiation depends on clock-frequency math and global module parameters; incorrect values can produce incompatible transfer settings. Error paths reset or complete all pending commands and must keep `current_req`, per-target `current_req`, DMA state, and queued commands consistent. The driver uses legacy PowerMac/mac-io infrastructure and architecture-specific I/O primitives, so portability outside that platform is intentionally low.

## Test/build signals
Build signals include successful compilation with `CONFIG_SCSI_MESH`, availability of PowerMac macio/DBDMA headers, and no prototype mismatches against the current SCSI host template and DMA APIs. Useful runtime signals are probe messages, successful `scsi_add_host()` and bus scan, command completion without `DID_ERROR`, correct reset recovery through `mesh_host_reset()`, clean suspend/resume with blocked and unblocked SCSI requests, and shutdown bus reset.

Targeted validation should exercise async and sync targets, reselection/disconnect, scatter-gather DMA, selection timeout, parity error, unexpected disconnect, SCSI bus reset, and host reset paths. Debugging can be narrowed with `debug_targets`; logs from `mesh_dump_regs()`, `dumplog()`, and `dumpslog()` are the main local observability hooks.
