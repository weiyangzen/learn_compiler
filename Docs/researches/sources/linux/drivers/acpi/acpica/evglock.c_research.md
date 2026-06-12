# Research: sources/linux/drivers/acpi/acpica/evglock.c

## Purpose
`evglock.c` implements ACPICA global-lock support. It installs and removes the fixed-event handler for global-lock release, coordinates the AML-visible hardware global lock with OS mutex/semaphore primitives, and translates the ACPI FACS global-lock handshake into a one-owner-at-a-time software abstraction.

## Important APIs And Data Structures
- Lifecycle: `acpi_ev_init_global_lock_handler()` and `acpi_ev_remove_global_lock_handler()`.
- Interrupt handler: internal `acpi_ev_global_lock_handler()`.
- Runtime lock operations: `acpi_ev_acquire_global_lock()` and `acpi_ev_release_global_lock()`.
- Key globals include `acpi_gbl_global_lock_present`, `acpi_gbl_global_lock_pending`, `acpi_gbl_global_lock_acquired`, `acpi_gbl_global_lock_handle`, `acpi_gbl_global_lock_mutex`, `acpi_gbl_global_lock_semaphore`, and `acpi_gbl_global_lock_pending_lock`.

## Control Flow
Initialization first bails out on hardware-reduced systems or when global-lock use is disabled. Otherwise `acpi_ev_init_global_lock_handler()` installs the fixed-event handler for `ACPI_EVENT_GLOBAL`, pessimistically marks the lock absent, and treats `AE_NO_HARDWARE_RESPONSE` as a nonfatal indication that the platform does not actually implement global-lock hardware. If hardware seems present, it creates the pending-lock spinlock state and marks the lock available.

`acpi_ev_remove_global_lock_handler()` clears the “present” flag, removes the fixed-event handler, and destroys the pending-lock object.

`acpi_ev_global_lock_handler()` runs in interrupt context when the firmware releases the hardware global lock. It checks whether ACPICA actually has a pending waiter, tolerates spurious interrupts by doing nothing if not, and signals the global-lock semaphore so the sleeping thread can retry acquisition.

`acpi_ev_acquire_global_lock()` first serializes callers on an OS mutex so ACPICA exposes the global lock as a standard single-owner mutex rather than allowing multiple threads to pile up on the hardware bit. It updates the external lock handle, then either succeeds immediately if the platform lacks hardware support or loops trying `ACPI_ACQUIRE_GLOBAL_LOCK` against the FACS. On failure to acquire, it sets `acpi_gbl_global_lock_pending`, releases the spinlock, sleeps on the semaphore, and retries when the interrupt handler wakes it.

`acpi_ev_release_global_lock()` is the inverse path: if hardware is present and currently acquired, it releases the FACS lock, clears state, and lets the next waiter proceed by unlocking the software mutex.

## Dependencies
- Fixed-event registration/removal APIs from the ACPI event layer.
- Interpreter-aware wait helpers from `acinterp.h` to release the interpreter while blocking.
- OS abstraction layer lock/semaphore primitives and FACS global-lock macros.

## Integration Points
- `evevent.c` installs this module’s initialization hook during event bring-up.
- AML synchronization and external ACPI global-lock interfaces share the same underlying state handled here.
- Interrupt-time global-lock release is delivered through the SCI/fixed-event infrastructure.

## Risks
- The split between hardware and software ownership is subtle; a mismatch between `acquired`, `pending`, and mutex state would deadlock or falsely serialize callers.
- Spurious global-lock interrupts are explicitly tolerated because bad firmware exists; removing that tolerance would create noisy failures.
- The file intentionally deviates from the older multi-owner behavior to avoid BIOS starvation, so compatibility expectations depend on this stronger serialization.
- Platforms without real global-lock hardware rely on the “present but disabled” fallback behaving exactly like a plain mutex.

## Test/Build Signals
- Strong runtime signals include errors on missing hardware response and semaphore-signal failures.
- Tests should cover absent-hardware fallback, spurious interrupts, contended acquisition/release, timeout behavior, and repeated mixed AML/external acquisitions updating the lock handle.
- Like other classic event files, this one is excluded for reduced-hardware builds.
