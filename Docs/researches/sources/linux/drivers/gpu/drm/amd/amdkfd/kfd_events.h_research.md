# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_events.h

## Purpose

This header defines the KFD event object shape and key constants shared between event implementation and interrupt callers. It separates low signal-event IDs from high non-signal IDs, defines the unsignaled signal-slot sentinel, and declares GPU interrupt event signaling.

## Important APIs/Data Structures

- `struct kfd_event` stores event ID, age counter, signaled and auto-reset state, event type, per-event spinlock, wait queue, optional user signal address, type-specific exception payloads, and RCU cleanup node.
- `KFD_FIRST_NONSIGNAL_EVENT_ID` and `KFD_LAST_NONSIGNAL_EVENT_ID` reserve the upper half of ID space for memory, hardware exception, and other non-signal events.
- `UNSIGNALED_EVENT_SLOT` is the 64-bit byte pattern placed in signal pages when an event is not signaled.
- Event type constants map to HSA event types for signal, hardware exception, debug, and memory events.
- `kfd_signal_event_interrupt` is the external entry point for interrupt-driven GPU signal events.

## Control Flow

- Event creation in `kfd_events.c` allocates low IDs for signal/debug events and high IDs for non-signal events using the constants defined here.
- GPU signaling writes an event ID or marker into a signal slot, interrupts KFD, and then `kfd_signal_event_interrupt` looks up and sets the matching `struct kfd_event`.
- Waiters sleep on the event wait queue stored in `struct kfd_event` and are activated by the implementation's set logic.
- RCU freeing lets interrupt-side lookup and process-side destruction overlap without immediately freeing the event object.

## Dependencies

- Includes Linux kernel, hashtable, list, wait, and type headers plus `kfd_priv.h` and KFD ioctl UAPI definitions.
- Type-specific payloads depend on UAPI structures such as `kfd_hsa_memory_exception_data` and `kfd_hsa_hw_exception_data`.
- The forward declarations for waiters and signal pages keep this header focused on the event object visible to other KFD code.

## Integration Points

- `kfd_events.c` is the primary implementation consumer.
- KFD interrupt processing uses `kfd_signal_event_interrupt` to translate PASID and partial ID data into event wakeups.
- Other KFD subsystems store or inspect `struct kfd_event` entries through process event IDRs and signal exceptions through implementation APIs.

## Risks

- The signal-slot sentinel must not collide with a valid event ID because GPU and CPU paths use it to distinguish signaled from unsignaled state.
- Event IDs rely on IDR signed integer behavior; changing ranges can break old userspace that maps only a limited number of signal slots.
- `struct kfd_event` contains unioned type-specific data, so code must only read the payload matching `type`.
- RCU lifetime requires all lockless readers to observe the intended synchronization rules from the implementation.

## Test/Build Signals

- Build signal: every included UAPI event payload type must be available and match implementation copy sizes.
- Runtime signal: signal and debug events should receive low IDs, while memory and hardware exception events should receive IDs from the non-signal range.
- Event interrupt tests should verify `UNSIGNALED_EVENT_SLOT` transitions and wait-queue wakeups for GPU-signaled events.
