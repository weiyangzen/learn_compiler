# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_hipd.c

## Purpose

`sym_hipd.c` is the hardware-independent core for the Symbios/LSI 53C8xx/53C1010 driver. It manages chip reset and initialization, clock/sync negotiation math, feature workarounds, SCRIPTS startup, start/done queues, CCB/LCB allocation, interrupt handling, SCSI message negotiation, phase mismatch recovery, residual calculation, task abort/reset recovery, and HCB attach/free.

## Important APIs/Data Structures

- Public hardware entry points include `sym_print_xerr()`, `sym_reset_scsi_bus()`, `sym_lookup_chip_table()`, `sym_put_start_queue()`, `sym_start_up()`, `sym_interrupt()`, `sym_clear_tasks()`, `sym_get_ccb()`, `sym_free_ccb()`, `sym_alloc_lcb()`, `sym_free_lcb()`, `sym_queue_scsiio()`, `sym_reset_scsi_target()`, `sym_abort_scsiio()`, `sym_complete_error()`, `sym_complete_ok()`, `sym_hcb_attach()`, and `sym_hcb_free()`.
- `sym_dev_table` maps PCI device/revision IDs to chip names, SCSI width/offset/divisor/burst capabilities, and feature flags.
- CCB state tracks the Linux command, physical script tables, data pointers, tag state, host/SCSI/extended status, negotiation status, and abort state.
- TCB/LCB state tracks target/LUN negotiation goals, active/reselect task tables, tag allocation, user flags, and queue-depth settings.
- Start and done queues are DMA-visible arrays of script words. `sym_put_start_queue()` publishes CCB DSAs to hardware, while `sym_wakeup_done()` consumes CCB DSAs completed by SCRIPTS.
- Firmware metadata (`struct sym_fw`) supplies script sizes, bases, setup, patching, and name used by `sym_hcb_attach()` and `sym_start_up()`.

## Control Flow

Attach flow saves BIOS/chip register settings, resets the chip, prepares chip and target settings, measures clocks where needed, allocates queues, target tables, script areas, CCB hash storage, initial CCBs, bad LUN/task trampolines, copies and binds firmware, initializes target bus-address tables, and runs the snoop/cache coherency test. Startup resets or clears FIFOs, rebuilds start/done queues, patches scripts, flushes busy CCBs on resets, programs chip registers and interrupt masks, downloads SCRIPTS to on-chip RAM when available, then starts the SCRIPTS processor.

Normal I/O flow starts when `sym_queue_scsiio()` builds an identify/tag/negotiation message, patches selection registers in the CCB, initializes status/data tracking, and calls back to the glue layer to build CDB/data descriptors. `sym_put_start_queue()` then publishes the job and signals the SCRIPTS processor. Successful hardware completions are placed in the done queue and consumed by `sym_wakeup_done()`, which calls `sym_complete_ok()`. Error completions stop in SCRIPTS and raise programmed interrupts, leading to `sym_complete_error()`, auto-sense setup, requeueing, or task recovery.

Interrupt flow begins in `sym_interrupt()`. It first handles interrupt-on-the-fly done-queue completions, then unstacks SCSI/DMA interrupt bits. Fast-path recoverable events dispatch to parity, phase mismatch, or programmed-interrupt handlers. Reset, bus-mode change, selection timeout, and unexpected disconnect paths restart or recover the SCRIPTS engine. Hard errors log register/script state and force a SCSI reset.

Negotiation flow uses `sym_prepare_nego()` to choose PPR, WDTR, or SDTR based on target goals and SPI capabilities. Message-in programmed interrupts call negotiation check/apply functions for sync, wide, and PPR. Applied values patch target transfer state, live CCB selection fields, chip registers, and SPI transport-visible target attributes.

Recovery flow uses the SEM bit to stop SCRIPTS at scheduler boundaries. `sym_sir_task_recovery()` chooses target reset, LUN clear, disconnected CCB abort, or not-yet-started abort, sends the correct SCSI control message, clears affected CCBs, and flushes completions. Bus reset and bus mode change restart all hardware state.

## Dependencies

The file depends on `sym_glue.h` for Linux wrappers, barriers, logging, host-private structures, and command completion callbacks. It depends on `sym_nvram.h` for host/target setup policy and NVRAM type strings. It uses register access macros, SCRIPTS address macros, queue helpers, DMA allocation helpers, status constants, feature flags, and message constants from the surrounding driver headers included through `sym_glue.h`.

Linux dependencies visible through the glue include `Scsi_Host`, `scsi_cmnd`, `scsi_device`, `scsi_target`, SPI transport fields/functions, PCI device IDs, kernel allocation, delays, and interrupt return types.

## Integration Points

`sym_glue.c` calls this file for command allocation/queueing, interrupt service, bus/target reset, abort, host attach/free, chip lookup, and register dumps. This file calls back into `sym_glue.c` for DMA/CDB setup, final command completion, Linux result construction, bus reset notification, and PCI bus error logging.

Firmware integration is tight: this file jumps to labels in `sym_fw2.h` such as `start`, `select`, `dispatch`, `complete_error`, `pm0_data`, `pm1_data`, `msg_bad`, `wdtr_resp`, `sdtr_resp`, `ppr_resp`, and abort/reselection fragments. SCRIPTS programmed interrupt numbers are decoded directly in `sym_int_sir()`.

SPI transport integration is represented by updates to `spi_period`, `spi_offset`, `spi_width`, `spi_iu`, `spi_dt`, `spi_qas`, and transfer agreement display. Hardware setup integrates with PCI capabilities and errata through feature flags and device IDs.

## Risks

The primary risk is concurrency with hardware. Start queue publication, done queue consumption, interrupt clearing, DMA memory visibility, and SCRIPTS restarts depend on exact register ordering and memory barriers. Small ordering changes can cause missed completions, stale DSAs, duplicate completion, or SCRIPTS running with partially updated tables.

Error recovery is complex and hardware-stateful. Phase mismatch handling reconstructs residual transfer descriptors from DSP/DBC/DFIFO/SCSI FIFO state; mistakes can corrupt data pointers or residual reporting. Task recovery assumes SCRIPTS can be stopped outside critical scheduler/done-queue sections; if that assumption fails, the code resets the bus. Negotiation logic must obey SPI rules and target quirks, especially PPR/DT/LVD limits.

Resource management is also delicate. HCB attach allocates many DMA-visible structures and returns `-ENXIO` on failure, relying on the caller to free the partially built HCB. CCB and LCB allocation maintain bus-address tables consumed by hardware; stale table entries can cause bad reselection handling or invalid DSA lookup. Chip errata handling is spread through setup and startup, so adding a device ID or changing feature flags can affect DMA, clocking, LED control, bus mode, and phase mismatch behavior.

## Test/Build Signals

Build signals include successful compilation across feature combinations for DAC mode, MMIO, IARB, optional device queueing, and chip feature flags. Attach/runtime signals include correct chip table lookup, plausible clock measurement, SCSI bus mode logging, successful snoop/cache test, script setup/bind/download, and SCRIPTS startup. I/O signals include stable queuecommand/completion under tagged and untagged workloads, correct auto-sense behavior on check condition, valid residuals, and no bad DSA reports.

Recovery signals include clean handling of selection timeout, unexpected disconnect, parity error, phase mismatch, message reject, queue full, target reset, abort, SCSI bus reset, and PCI bus errors. Hardware-level failures show up as hard-error logs with script offsets/register dumps, cache test failures, suspicious reset bus data, unknown interrupt logs, repeated bus resets, or stalled EH completions.
