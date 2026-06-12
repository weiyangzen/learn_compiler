# Research: sources/linux/drivers/char/tpm/xen-tpmfront.c

## Purpose
Implements the Xen frontend for a virtual TPM device. It exposes the Xen shared-page transport as a `tpm_chip`, so generic TPM core code can send commands, wait for completion, and read responses through a paravirtualized backend.

## Important APIs/Data Structures
- `struct tpm_private`: frontend state tying together the `tpm_chip`, Xenbus device, shared page, event channel, IRQ, and wait queue.
- `struct tpm_class_ops tpm_vtpm`: TPM core callback table that maps generic TPM operations onto Xen shared memory state transitions.
- `wait_for_tpm_stat()` and `wait_for_tpm_stat_cond()`: common wait logic used by send/receive and cancellation handling.
- `vtpm_send()` / `vtpm_recv()`: data-plane entry points that copy TPM command/response bytes into and out of the shared page payload area.
- `setup_ring()` / `ring_free()`: Xenbus setup and teardown for grant-backed shared memory and event-channel binding.

## Control Flow
Module init registers a Xenbus frontend only when running in a Xen PV-capable guest. Probe allocates `tpm_private`, allocates a `tpm_chip`, creates the shared ring and event channel, then registers the chip with the TPM subsystem. Runtime I/O is state-driven: `vtpm_send()` waits for idle, copies a request into the shared page, marks `VTPM_STATE_SUBMIT`, notifies the backend, and waits again for completion or cancellation. `vtpm_recv()` validates the shared-page state, waits for a result state if needed, and copies the response out. Interrupts from the event channel wake the wait queue when the backend reaches `IDLE` or `FINISH`. Remove/resume tear down and recreate the frontend, while `backend_changed()` tracks Xenbus state transitions and enforces protocol v2 support.

## Dependencies
- Xen guest infrastructure: Xenbus, grant tables, event channels, shared-page helpers, and Xen platform detection.
- TPM core interfaces from `tpm.h`, especially `tpmm_chip_alloc()`, `tpm_chip_register()`, and timeout helpers.
- Linux wait queues, interrupt delivery, and endian helpers for TPM ordinals.

## Integration Points
The driver bridges Xen transport details to the TPM subsystem through `tpm_class_ops`, so upper TPM layers do not know they are talking to a Xen backend. It also integrates with Xenstore by publishing `ring-ref`, `event-channel`, and `feature-protocol-v2`, and it reacts to backend Xenbus lifecycle changes. Suspend/resume is intentionally modeled as a full remove/reprobe because in-flight vTPM state is not preserved.

## Risks
The shared-page layout is trusted heavily; invalid `nr_extra_pages` or backend-written lengths can turn into truncated responses or `-EIO`. Timeout paths always issue cancellation but treat most failures as `-ETIME`, which can hide the distinction between signal interruption and backend failure. The driver also assumes a single-page payload window after `shr_data_offset()`, so protocol mismatches around extra pages are high-impact.

## Test/Build Signals
Build signals are successful compilation against Xen and TPM frontend APIs. Runtime confidence comes from Xenbus probe success, event-channel interrupt delivery, successful `tpm_chip_register()`, and the absence of timeout or protocol-v2 errors in kernel logs. Suspend/resume and backend reconnect paths are especially important regression points.
