# Research: sources/linux/arch/m68k/atari/stdma.c

## Purpose
Serializes access to the shared Atari ST-DMA interrupt path across competing devices such as floppy, ACSI, IDE, and Falcon SCSI.

## Important APIs/Data Structures
Defines lock state `stdma_locked`, current ISR pointers `stdma_isr` and `stdma_isr_data`, wait queue `stdma_wait`, exported helpers `stdma_try_lock()`, `stdma_lock()`, `stdma_release()`, `stdma_is_locked_by()`, `stdma_islocked()`, init entry `stdma_init()`, and shared IRQ handler `stdma_int()`.

## Control Flow
`stdma_try_lock()` acquires the lock atomically with interrupts disabled and records the caller’s ISR. `stdma_lock()` sleeps until the lock becomes available. `stdma_release()` clears ownership and wakes waiters. `stdma_init()` requests the shared ST-DMA IRQ, and `stdma_int()` forwards that interrupt to the currently registered device ISR if one exists.

## Dependencies
Depends on Atari IRQ numbering, wait queues, and the shared hardware model described in the comments.

## Integration Points
Initialized from `ataints.c`. Device drivers that use the ST-DMA path rely on this file as a software arbiter for a hardware resource that cannot be shared naively.

## Risks
This is effectively a custom semaphore over an interrupt path. Callers must not misuse it from IRQ context, and forgotten releases can deadlock storage-related operations. The handler forwarding model assumes exactly one active owner.

## Test/Build Signals
Built for all Atari kernels. Runtime validation is conflict-free operation among ST-DMA consumers and correct wake/sleep behavior under contention.
