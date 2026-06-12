# Research: sources/linux/arch/powerpc/include/asm/mpic_msgr.h

## Purpose
Defines the interface to MPIC message registers, which are mailbox-like interrupt/message sources. It combines resource acquisition APIs with simple inline read/write/clear/destination helpers.

## Important APIs/Data Structures
Important pieces are `struct mpic_msgr`, `mpic_msgr_get()`, `mpic_msgr_put()`, `mpic_msgr_enable()`, `mpic_msgr_disable()`, `mpic_msgr_write()`, `mpic_msgr_read()`, `mpic_msgr_clear()`, `mpic_msgr_set_destination()`, and `mpic_msgr_get_irq()`.

## Control Flow
The runtime flow is: acquire a register with `mpic_msgr_get()`, optionally bind it to a destination CPU and enable it, write messages that may trigger interrupts, read/clear them on the receive side, then return the resource with `mpic_msgr_put()`.

## Dependencies
Dependencies include spinlocks, SMP CPU-ID translation (`get_hard_smp_processor_id()`), and big-endian MMIO accessors from `asm/io.h`.

## Integration Points
Integration points include mailbox-style inter-CPU or device-to-CPU signaling on platforms whose MPIC exposes message registers in device tree.

## Risks
Risk is mostly around resource ownership and addressing. The comments make it clear that `mpic_msgr_get()` can fail with busy or no-device conditions, and destination programming depends on translating Linux CPU numbers into hardware IDs correctly.

## Test/Build Signals
Build signals are compile coverage in MPIC-message-register users. Runtime validation should cover acquisition failure modes, interrupt-capable versus non-interrupt-capable registers, message delivery, and CPU destination routing.
