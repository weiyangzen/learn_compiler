# Research: sources/linux/drivers/scsi/imm.c

## Purpose

This file implements the low-level SCSI host driver for the Iomega MatchMaker parallel-port SCSI adapter embedded in ZIP Plus drives. It binds to parallel ports, probes for an attached adapter/device, exposes a single-command SCSI host to the midlayer, and bit-bangs or EPP-transfers SCSI command/data/status phases over the parallel port.

## Important APIs and Data Structures

- `imm_struct` is the adapter instance: parport device, base addresses, transfer mode, current SCSI command, delayed work item, command start time, transfer flags, parport arbitration state, device number, wait queue, host pointer, and list linkage.
- Module parameter `mode` selects autodetect, SPP nibble, PS/2 byte, EPP 8-bit, EPP 16-bit, or EPP 32-bit transfer mode.
- `struct scsi_host_template imm_template` registers SCSI callbacks: `queuecommand`, abort, host reset, BIOS geometry, proc show/write, `can_queue = 1`, and private command size for `struct scsi_pointer`.
- `struct parport_driver imm_driver` attaches and detaches instances as parallel ports appear/disappear.
- Transfer helpers include `imm_wait()`, `imm_negotiate()`, `imm_out()`, `imm_in()`, `imm_cpp()`, `imm_select()`, `imm_connect()`, and `imm_disconnect()`.

## Control Flow

Attach starts in `imm_attach()` and `__imm_attach()`. The driver allocates `imm_struct`, registers a parport device callback, claims the port, initializes/reset-probes the adapter through `imm_init()` and `device_check()`, releases the port, allocates a SCSI host, stores the adapter pointer in host private data, adds the host, and scans it.

Command submission enters `imm_queuecommand_lck()`. Because the adapter handles one command at a time, the driver stores `cur_cmd`, initializes command phase to zero, schedules delayed work, and requests the parport. The work function `imm_interrupt()` repeatedly calls `imm_engine()`; if more waiting is needed, it reschedules itself one tick later.

`imm_engine()` is a phase machine. It waits for parport ownership, connects to the adapter, selects the SCSI target, sends CDB bytes, initializes scatter-gather tracking, determines data direction and data phase, negotiates read mode when needed, transfers data through `imm_completion()`, handles post-data cleanup, reads status/message bytes, and completes the command. `imm_completion()` performs burst data movement for sector-sized read/write commands and yields after roughly a timer tick to avoid monopolizing CPU.

Error handling is limited. `imm_abort()` can only abandon commands before the SCSI command has actually been sent. `imm_reset()` disconnects if necessary, reconnects, pulses reset, and forgets the current command. Detach cancels work, removes the SCSI host, unregisters the parport device, and frees state.

## Dependencies

The file depends on Linux parport APIs, workqueues, delays, low-level I/O port operations, SCSI midlayer APIs, scatter-gather helpers, and the local `imm.h` register/mode definitions. Hardware access uses `inb/outb`, string I/O helpers (`insb/insw/insl`, `outsb/outsw/outsl`), and parallel-port claim/release callbacks.

## Integration Points

- Parport integration is through `parport_register_dev_model()`, `parport_claim()`, wakeup callbacks, and `module_parport_driver()`.
- SCSI integration is through `scsi_host_alloc()`, `scsi_add_host()`, `scsi_scan_host()`, `scsi_done()`, abort/reset callbacks, and command-private `struct scsi_pointer` state.
- `/proc/scsi/imm/*` style hooks are implemented through `show_info` and `write_info`, allowing the transfer mode to be viewed and changed.
- The driver uses the local register accessor macros from `imm.h` to translate SCSI-ish phases to parallel-port control/status/data register operations.

## Risks

- The driver is timing-sensitive and depends on busy waits, `udelay()`, `mdelay()`, and delayed-work polling because the adapter does not generate normal interrupts.
- Only one command can be active. Any midlayer or driver bug that queues while `cur_cmd` is set is reported but not deeply recovered.
- Abort after command transmission is unsupported due to hardware limitations.
- Transfer mode autodetection and EPP/ECP handling are hardware-dependent; stale timeout bits or FIFO contents can cause false failures.
- Odd-length scatter-gather segments are rounded for byte-pair transfers, which requires care around residual accounting and buffer boundaries.

## Test and Build Signals

- Build coverage requires the parport and SCSI host infrastructure plus this driver enabled.
- Attach/probe success should log a found device, selected transfer mode, communication established, host add, and scan.
- Functional validation should cover TEST UNIT READY probing, reads, writes, scatter-gather transfers, reset, detach while idle, detach with delayed work pending, and mode changes through the proc interface.
- Failure signals include `imm timeout in imm_wait`, `Unable to establish communication`, ECP sync failures, EPP timeout/bus busy results, and `No devices found`.
