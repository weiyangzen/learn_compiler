# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_events.c

## Purpose

This file implements KFD process events. It creates and destroys signal, debug, memory, and hardware exception events; maps signal pages; waits on event sets; handles GPU interrupt signaling; checkpoints/restores events for CRIU; and translates GPU faults, resets, poison, and process teardown into userspace-visible events and Unix signals.

## Important APIs/Data Structures

- `struct kfd_event_waiter` wraps a wait queue entry with event pointer, activation state, and optional event-age tracking.
- `struct kfd_signal_page` tracks the kernel and user mapping of signal slots used by GPU-signaled events.
- Event lifecycle functions include `kfd_event_init_process`, `kfd_event_free_process`, `kfd_event_create`, `kfd_event_destroy`, `kfd_set_event`, and `kfd_reset_event`.
- Wait and mmap functions include `kfd_wait_on_events`, `kfd_event_mmap`, and `kfd_kmap_event_page`.
- Interrupt and exception entry points include `kfd_signal_event_interrupt`, `kfd_signal_hw_exception_event`, `kfd_signal_vm_fault_event`, `kfd_signal_reset_event`, `kfd_signal_poison_consumed_event`, and `kfd_signal_process_terminate_event`.

## Control Flow

- Process event initialization creates an IDR, reserves event ID 0 as a bogus-event fast path, and initializes event locking.
- Signal/debug event creation allocates or reuses a signal page, allocates a low event ID/slot, initializes the slot to `UNSIGNALED_EVENT_SLOT`, and returns mmap offset and slot index to userspace.
- Non-signal events allocate IDs from the upper half of the signed ID space to avoid colliding with signal slots.
- Waiting copies event descriptors from userspace, installs waiters under `event_mutex`, checks completion immediately, then sleeps interruptibly until any/all events activate, timeout expires, or a signal interrupts the wait.
- Interrupt signaling looks up the process by PASID, tries a partial-ID fast path when valid bits are supplied, acknowledges signal slots, and falls back to scanning IDR entries or signal slots for signaled events.
- Fault/reset paths iterate process events, fill memory or hardware exception data, set events, and in some cases send SIGSEGV, SIGBUS, or SIGTERM.

## Dependencies

- Depends on `kfd_events.h`, KFD process lookup/refcounting, process-device data, DQM eviction, and KFD queue reset state.
- Uses UAPI event structs and constants from `kfd_ioctl.h`.
- Uses Linux IDR, RCU, SRCU process iteration, wait queues, spinlocks, mutexes, signal delivery, userspace copy, page allocation, and VMA remapping.
- Calls amdgpu VM/task-info helpers while reporting reset queue diagnostics.

## Integration Points

- Chardev ioctls use this file for event create, destroy, set, reset, wait, mmap, and CRIU event state transfer.
- Interrupt processing in KFD calls `kfd_signal_event_interrupt` for GPU mailbox/signal interrupts.
- DQM and device reset paths call reset and terminate event helpers to notify affected processes.
- VM fault handling calls memory exception signaling and can trigger process-device eviction.
- CRIU restore can import a userspace-backed signal page by translating a KFD memory handle and mapping it into the kernel.

## Risks

- Event lifetime is protected by a mix of `event_mutex`, RCU, per-event spinlocks, and wait queue state. Missing one can lead to use-after-free or missed wakeups.
- Auto-reset behavior depends on whether waiters are present and whether wait interruption should undo an auto-reset; this is subtle around `-ERESTARTSYS`.
- Partial event ID lookup is a performance optimization. If firmware updates or valid-bit semantics change, fallback scanning must still catch all signaled slots.
- Signal pages can be kernel-allocated or user-BO backed for CRIU; cleanup differs through `need_to_free_pages`.
- Exception paths intentionally send Unix signals in addition to KFD events. Userspace may observe both, and no-event cases can terminate processes depending on module parameters.

## Test/Build Signals

- Build signal: UAPI event/CRIU structures and KFD process helpers must match this file's copies and IDR usage.
- Runtime tests should cover signal event mmap, CPU set/reset, GPU signal interrupt, immediate timeout, finite timeout, infinite wait, any/all waits, auto-reset, and event destruction during waits.
- Fault tests should validate memory exception payloads, HW exception reset causes, poison-consumed SIGBUS, process terminate signaling, and per-queue reset filtering.
- CRIU tests should checkpoint and restore signal, debug, memory, and hardware exception events while preserving IDs and signal page handles.
