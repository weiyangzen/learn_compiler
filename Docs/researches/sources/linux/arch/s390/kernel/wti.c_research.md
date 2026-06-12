# Research: sources/linux/arch/s390/kernel/wti.c

## Purpose
- Implements support for Warning Track Interruption (WTI), using a high-priority per-CPU thread to acknowledge the interrupt quickly and capture missed-grace-period diagnostics.

## Important APIs and Data Structures
- Per-CPU `struct wti_state` stores debug counters, the percpu RT thread pointer, and a `pending` flag.
- `wti_interrupt()`: external interrupt handler that disables I/O interrupts, snapshots debug context, and wakes the per-CPU thread.
- `wti_thread_fn()`: RT-thread body that issues `diag49c(DIAG49C_SUBC_ACK)` and re-enables interrupts.
- Debug exposure includes `debugfs` file `wti/stat` and `s390dbf` entries via `wti_dbg`.

## Control Flow
- During init, the code checks `sclp.has_wti`, registers the percpu thread set, boosts each thread to near-maximum FIFO priority, requests the external IRQ, registers the IRQ subclass, and registers with DIAG 49C.
- On interrupt, the handler disables I/O interrupts to avoid acknowledgment latency, stores current PID and kernel/user location, marks the CPU pending, and wakes the percpu thread.
- The thread clears `pending`, voluntarily yields to the hypervisor via `diag49c(DIAG49C_SUBC_ACK)`, and if the grace period was missed records the event before reenabling interrupts.

## Dependencies
- SCLP capability bits, DIAG 49C hypervisor interface, percpu hotplug-thread infrastructure, external interrupt registration, `debugfs`, and `s390dbf`.

## Integration Points
- Hooks into the s390 external interrupt system with `EXT_IRQ_WARNING_TRACK`.
- Exposes operator/debugger visibility through `debugfs` and debug buffers.

## Risks
- The feature depends on very fast acknowledgment; incorrect interrupt masking or thread scheduling priority would defeat its purpose.
- Initialization has several ordered failure paths (thread, IRQ, subclass, DIAG registration, debug facilities) that must unwind cleanly.

## Test/Build Signals
- Runtime signals include successful late init on WTI-capable machines, a readable `debugfs/wti/stat`, and debug-buffer entries when grace periods are missed.
