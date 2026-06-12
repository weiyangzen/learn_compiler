# Research: sources/linux/arch/m68k/include/asm/atari_stdma.h

## Purpose
This header exposes the arbitration API for Atari ST-DMA, a shared hardware resource that multiple drivers must coordinate to use safely.

## Important APIs/Data Structures
The API consists of `stdma_try_lock`, `stdma_lock`, `stdma_release`, `stdma_islocked`, `stdma_is_locked_by`, and `stdma_init`. Lock ownership is represented by an `irq_handler_t` plus opaque `void *data`, which ties DMA ownership to the interrupt handler expected to service completion or hardware events.

## Control Flow
The control flow is explicit locking: a client tries to acquire or blocks until it acquires ST-DMA ownership, performs its DMA transaction, then releases ownership. Queries allow drivers to inspect whether the DMA engine is currently reserved and by whom.

## Dependencies
The header depends on `linux/interrupt.h` for `irq_handler_t` and on an implementation that serializes access to the shared controller.

## Integration Points
It is a coordination point for Atari floppy, ACSI/SCSI, IDE-on-ST-DMA, and other legacy devices that must not program the ST-DMA engine concurrently.

## Risks
This is a global serialization primitive around scarce hardware, so failure to honor the lock protocol can corrupt transfers across unrelated devices. Because the owner identity is tied to an IRQ handler, mis-registration can also make debugging resource leaks harder.

## Test/Build Signals
Build validation is successful inclusion by Atari DMA clients. Runtime signals are deadlock-free lock/unlock behavior and correct serialized DMA operation across competing drivers.
