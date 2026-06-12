# Research: sources/linux/drivers/char/ipmi/ipmi_ssif.c

## Purpose
Implements the host-side SSIF transport over SMBus/I2C for the Linux IPMI stack. The file combines discovery, a message scheduler, multipart SMBus framing, alert/watch handling, sysfs statistics, and registration with the generic IPMI SMI core.

## Important APIs/data structures
- `struct ssif_info`: central per-interface object containing the IPMI SMI hooks, queue state, timers, worker thread state, multipart buffers, watch/alert flags, capabilities, and statistics.
- `sender()`, `start_next_msg()`, `start_send()`, `start_resend()`: enqueue and transmit outbound IPMI messages, including multipart writes.
- `msg_written_handler()` and `msg_done_handler()`: drive the asynchronous write/read completion path and deliver replies to `ipmi_smi_msg_received()`.
- `handle_flags()`, `start_flag_fetch()`, `start_event_fetch()`, `start_recv_msg_fetch()`: process SSIF message flags, incoming events, watchdog pretimeouts, and BMC-originated messages.
- Discovery/registration surfaces: `ssif_probe()`, `ssif_remove()`, `ssif_i2c_driver`, and the auxiliary platform driver for DMI/ACPI-created devices.

## Control flow
- Driver init optionally registers the platform helper, computes the address scan list, and registers an `i2c_driver`.
- Probe allocates `ssif_info`, detects capabilities such as max transfer sizes and multipart behavior, creates sysfs stats, starts a worker thread, and registers the interface with the IPMI core.
- Outbound messages are queued in `waiting_msg`; `start_next_msg()` starts transmission when the interface is idle, `msg_written_handler()` waits for alert/retry timing, and `start_get()` begins the response read.
- Inbound completion logic handles single-part or multipart reads, validates framing, updates stats, and routes completed replies, events, or flag-driven fetches.
- Shutdown removes sysfs state, stops timers/thread, unregisters the SMI, and drops the I2C client association.

## Dependencies
- Linux I2C/SMBus, timers, kthreads, ACPI, DMI, and the generic IPMI SMI APIs.
- `ipmi_dmi.h` for SMBIOS-derived addresses and metadata.

## Integration points
- Registers `struct ipmi_smi_handlers` with the IPMI core rather than exposing a userspace character device directly.
- Cooperates with SMBus alerts, platform-generated devices, and sysfs consumers of per-interface statistics.
- Interacts with watchdog support through message flags and `ipmi_smi_watchdog_pretimeout()`.

## Risks
- Concurrency is non-trivial: spinlocks, timers, a worker thread, and IPMI message callbacks all share transport state.
- Multipart framing has several protocol-specific corner cases, especially around controllers where command `0x08` behaves inconsistently.
- Discovery paths can overlap between ACPI and SMBIOS; the file contains duplicate-removal logic because wrong precedence would register the same BMC twice.

## Test/build signals
- Build signals include the `i2c_driver`, optional platform driver, sysfs stats group, and module parameters such as `addr`, `adapter_name`, `slave_addrs`, `alerts_broken`, `dbg`, `dbg_probe`, `tryacpi`, and `trydmi`.
- Runtime signals include per-interface sysfs counters, probe debug logs, and warning paths for malformed flag/event/message responses.
