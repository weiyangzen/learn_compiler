# Research: sources/linux/drivers/s390/cio/qdio_main.c

## Purpose
`qdio_main.c` implements the public QDIO lifecycle and queue processing API. It establishes and activates queues, processes inbound/outbound SLSB state transitions, handles QDIO interrupts, starts/stops polling, shuts down/free resources, and initializes the QDIO module.

## Important APIs and Data Structures
- Exports `qdio_allocate()`, `qdio_establish()`, `qdio_activate()`, `qdio_shutdown()`, `qdio_free()`, `qdio_get_ssqd_desc()`, `qdio_inspect_input_queue()`, `qdio_inspect_output_queue()`, `qdio_add_bufs_to_input_queue()`, `qdio_add_bufs_to_output_queue()`, `qdio_start_irq()`, and `qdio_stop_irq()`.
- Uses `struct qdio_irq`, `struct qdio_q`, SLSB states, SIGA functions, QEBSM SQBS/EQBS, and performance counters from `qdio.h`.
- Uses CCW establish/activate commands discovered through CIWs.

## Control Flow
- Allocation reserves `qdio_irq`, a CCW, CHSC page, QDR page, queues, and per-device debug area, then attaches the IRQ object to `cdev->private->qdio_data`.
- Establish validates init data, sets up queue structures, establishes thin interrupts, starts the establish CCW, waits for interrupt-driven state transition, fetches SSQD, initializes buffer states, prints device info, and creates debugfs entries.
- Activate starts the activate CCW and moves to ACTIVE unless an error/stop state appears.
- Input inspection scans adapter-owned primed/error buffers, acknowledges or batches them, updates `first_to_check`, and returns a count to the caller.
- Output inspection scans completed/error output buffers and releases them from `nr_buf_used`.
- Add-buffer APIs set SLSB states, update counters, and issue SIGA read/write/sync as required by the subchannel.
- Interrupt handling dispatches establish completion, cleanup completion, PCI data interrupts, activation checks, and retry-on-deferred-condition-code.

## Dependencies
- Depends on CCW device operations, QDIO setup/debug/thinint files, CIO/CSS helpers, QDIO public headers, s390 SIGA assembly, CHSC SSQD data, wait queues, and module init/exit.

## Integration Points
- Upper-layer network/storage drivers allocate and operate queues through this exported API.
- `qdio_setup.c` owns queue/QDR/QIB layout; `qdio_thinint.c` owns adapter interrupt delivery; `qdio_debug.c` owns debugfs and debug feature state.
- CCW device interrupt handler is replaced with `qdio_int_handler()` during setup and restored on shutdown.

## Risks
- Buffer state transitions are concurrency- and memory-order-sensitive; barriers around SLSB writes are necessary for adapter visibility.
- Busy-bit retry logic can wait up to the configured retry window and must distinguish target full, busy, no buffers, and I/O errors.
- Poll-state gating between thin interrupts and `qdio_start_irq()`/`qdio_stop_irq()` can lose initiative if indicators are not rechecked.
- This snapshot shows an extra closing brace in `qdio_int_handler()`, a build-risk signal for the subset.

## Test/Build Signals
- Build must link all QDIO files and exported public QDIO symbols.
- Runtime tests should cover allocate/free, establish/activate, shutdown via halt and clear, input/output add/inspect, QEBSM and non-QEBSM paths, thin and non-thin interrupts, PCI interrupts, busy-bit retry, activation check, and debug/perf counter behavior.
