# Research: sources/linux/drivers/scsi/qlogicpti.c

## Purpose

This file implements the Performance Technologies/QLogic ISP SBUS SCSI host adapter driver. It handles Open Firmware platform probing, SBUS register mapping, firmware loading, mailbox commands, request/response ring setup, DMA mapping, command queueing, interrupt completion, error handling, and SCSI host registration.

## Important APIs/Data Structures

- `qlogicpti_mbox_command()`: serializes mailbox commands through SBUS semaphore and HCCTRL/MBOX registers.
- `qlogicpti_load_firmware()`: requests `qlogic/isp1000.bin`, validates checksum, writes firmware words to adapter RAM, verifies checksum, executes firmware, and records revision.
- `qlogicpti_reset_hardware()`: resets controller/bus state, configures SBUS bursts and timing, initializes firmware request/response queues, target parameters, retry/tag settings, and marker state.
- `qpti_map_regs()`, `qpti_register_irq()`, `qpti_map_queues()`: probe helpers for register I/O mapping, IRQ registration, and coherent queue allocation.
- `cmd_frob()`, `marker_frob()`, `load_cmd()`: construct request queue entries, marker entries, and continuation entries from `scsi_cmnd` plus scatter-gather data.
- `qlogicpti_queuecommand()`: host-template queuecommand callback that reserves request slots, emits marker entries when required, loads commands, and updates dynamic queue limits.
- `qlogicpti_intr_handler()` and `qpti_intr()`: process response queue entries, translate completion statuses, unmap DMA, build a done queue, and call `scsi_done()`.
- `qlogicpti_abort()` and `qlogicpti_reset()`: SCSI EH callbacks issuing mailbox abort or bus reset commands.
- `qpti_template`: SCSI host template for the driver.
- `qpti_sbus_probe()` and `qpti_sbus_remove()`: platform-driver lifecycle hooks.

## Control Flow

The platform driver matches Open Firmware node names and calls `qpti_sbus_probe()`. Probe allocates a `Scsi_Host`, fills `struct qlogicpti`, maps registers, requests a shared IRQ, reads initiator ID, burst sizes, and clock, allocates coherent request/response rings, loads firmware, checks PTI terminal power/fuse status when applicable, resets and initializes hardware, registers the SCSI host, adds the instance to the driver chain, and scans the bus.

Command submission starts in `qlogicpti_queuecommand_lck()`. It reads the firmware request-out pointer, advances the local input pointer, optionally writes a synchronization marker, fills a command entry, maps scatter-gather buffers, writes continuation entries if needed, records the command in `cmd_slots`, updates `MBOX4`, and adjusts `host->can_queue`/`sg_tablesize`.

Interrupt handling checks SBUS RISC interrupt state, clears RISC IRQ, handles async mailbox events, walks response entries from `res_out_ptr` to firmware's input pointer, maps firmware handles back to `scsi_cmnd`, copies sense data, translates completion status, unmaps DMA, updates counters and firmware output pointer, and completes commands outside the response walk under the host lock.

## Dependencies

The driver depends on SBUS/Open Firmware platform APIs, coherent DMA allocation, firmware loading, SCSI midlayer callbacks, block request timeout data, scatter-gather DMA mapping, IRQ handling, and SPARC-specific register access helpers. Its hardware constants, queue entry formats, mailbox opcodes, and private state are defined in `qlogicpti.h`.

## Integration Points

- Platform bus: Open Firmware device IDs (`ptisp`, `PTI,ptisp`, `QLGC,isp`, `SUNW,isp`) bind to `qpti_sbus_driver`.
- Firmware loader: requires `MODULE_FIRMWARE("qlogic/isp1000.bin")` to be available.
- SCSI core: `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, queuecommand, sdev configuration, abort, and reset callbacks.
- DMA API: coherent queues and per-command scatter-gather mapping/unmapping.
- IRQ subsystem: shared IRQ registration with `qpti_intr`.
- Hardware mailbox/ring protocol: `MBOX4` tracks request queue pointer and `MBOX5` tracks response queue pointer.

## Risks

- Firmware availability and checksum validity are hard requirements for probe success.
- Mailbox operations use bounded polling but many failures only log and continue for non-forced setup commands.
- Request queue overflow completes commands with `DID_BUS_BUSY`, and comments note historical midlayer behavior around ignored return values.
- `load_cmd()` may return failure after DMA mapping or after writing continuation entries; careful cleanup is important because partially prepared queue entries can be risky.
- Dynamic `can_queue` and `sg_tablesize` updates include a documented workaround subtracting 64 slots, signaling known fragility.
- Error handling depends on matching firmware handles to `cmd_slots`; stale or corrupted handles can lose command ownership.
- PTI-specific status register checks can fail probe for fuse, terminal power, or differential/single-ended mismatch.

## Test/Build Signals

- Build signals include availability of SPARC/SBUS headers and successful linkage with SCSI, firmware, DMA, and platform-driver APIs.
- Probe logs report IRQ, SCSI ID, firmware version, FCode, Ultra/Fast mode, and differential or single-ended interface.
- Runtime signals include successful firmware load, queue initialization, device scan, command completions, and DMA unmap balance.
- Fault scenarios to exercise include missing firmware, checksum failure, mailbox timeout, queue overflow, abort, bus reset, async bus reset, and terminal power/fuse errors.
