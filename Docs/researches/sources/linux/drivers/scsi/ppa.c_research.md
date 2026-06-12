# Research: sources/linux/drivers/scsi/ppa.c

## Purpose
`ppa.c` is the low-level SCSI host adapter driver for the Iomega PPA3 parallel-port SCSI interface embedded in ZIP drives. It registers as a parport driver, probes usable transfer mode, creates a one-command SCSI host, and emulates interrupt-driven progress with delayed work because the adapter does not provide real interrupts.

## Important APIs/Data Structures
- `ppa_struct` stores the parport device, base address, transfer mode, current SCSI command, delayed work item, timeout/reconnect state, wait queue, SCSI host, and global host list node.
- `mode` module parameter selects autodetect, SPP nibble/byte, or EPP 8/16/32-bit transfer modes.
- Parport helpers `ppa_pb_claim()`, `ppa_pb_dismiss()`, `ppa_pb_release()`, and `ppa_wakeup()` arbitrate shared parallel-port ownership.
- Transfer helpers include `ppa_wait()`, `ppa_byte_out()`, `ppa_byte_in()`, `ppa_nibble_in()`, `ppa_out()`, `ppa_in()`, `ppa_connect()`, `ppa_disconnect()`, `ppa_select()`, and `ppa_reset_pulse()`.
- SCSI integration is through `ppa_template`, `ppa_queuecommand_lck()`, `ppa_abort()`, `ppa_reset()`, `ppa_biosparam()`, and proc show/write hooks.

## Control Flow
The parport core calls `ppa_attach()`, which delegates to `__ppa_attach()`. Attach allocates `ppa_struct`, registers a parport device, claims the port, detects/initializes the PPA interface with `ppa_init()` and `device_check()`, allocates a SCSI host, links it into `ppa_hosts`, registers it with `scsi_add_host()`, and scans for devices.

Queueing a command records it as `cur_cmd`, initializes `struct scsi_pointer` phase to zero, schedules delayed work, and attempts to claim the parport. `ppa_interrupt()` repeatedly calls `ppa_engine()` until the phase machine completes. The engine waits for parport ownership, connects to the adapter, selects the SCSI ID, sends CDB bytes, sets up scatter/gather state, transfers data in burst or byte-sized chunks using `ppa_completion()`, reads final status/message bytes, then completes the command via `scsi_done()`.

Detach removes the matching host from `ppa_hosts`, removes it from the SCSI mid-layer, drops the host reference, unregisters the parport device, and frees driver state. Abort succeeds only before a command has been sent to the SCSI bus; reset disconnects if needed, pulses reset, and clears the current command.

## Dependencies
- Local `ppa.h` supplies transfer-mode constants, low-level port I/O macros, timing constants, and mode strings.
- Kernel parport APIs provide shared-port registration, claiming, callbacks, and port metadata.
- SCSI mid-layer APIs provide host allocation/registration, queuecommand wrapping, command private storage, scatter/gather traversal, EH hooks, and completion.
- I/O port primitives from `asm/io.h`, delay/jiffies helpers, workqueues, wait queues, spinlocks, and module parameters are required.

## Integration Points
- Integrates with the parport subsystem through `struct parport_driver ppa_driver` and `module_parport_driver()`.
- Integrates with SCSI through `struct scsi_host_template ppa_template`; host private data points back to `ppa_struct`.
- Exposes legacy proc-style adapter information and tuning through `.show_info` and `.write_info`.
- Uses SCSI command private storage as `struct scsi_pointer` for phase and scatter/gather progress.

## Risks
- The protocol is timing-sensitive and relies on busy waits, `udelay()`, jiffies, and polling; small changes can affect unreliable parallel-port hardware.
- There is only one active command per adapter, and abort semantics are limited once the SCSI command is sent.
- Parport ownership is asynchronous; races around `wanted`, `cur_cmd`, delayed work, detach, and error paths need careful locking.
- EPP/ECP mode detection and reset behavior depend on port capabilities and register side effects.
- Scatter/gather progress is manually tracked through `struct scsi_pointer`; mistakes can overrun buffers or skip SG segments.

## Test/Build Signals
- Build signals include successful compilation with parport, SCSI, workqueue, and I/O port APIs.
- Runtime signals include parport attach logs, successful `ppa_init()`/`device_check()`, SCSI host registration, device scan, and stable command completion through delayed work.
- Functional testing should cover autodetect and explicit modes, read/write SG transfers, timeout paths, abort before and after bus selection, reset handling, and detach while no command is active.
