# Research: sources/linux/include/linux/irqchip/irq-bcm2836.h

## Purpose
This header defines local interrupt controller register offsets and IRQ IDs for the BCM2836 root interrupt controller used by Raspberry Pi 2-class systems.

## Important APIs and Data Structures
It defines local control, prescaler, GPU/PM routing, timer/mailbox control, pending, FIQ, mailbox set/clear offsets, and local IRQ IDs for timers, mailboxes, GPU fast IRQ, and PMU fast IRQ.

## Control Flow
The BCM2836 irqchip driver uses these constants to route GPU/PMU interrupts, enable per-CPU timer and mailbox interrupts, read pending bits, and implement mailbox-based IPIs.

## Dependencies
The header is macro-only and assumes BCM2836 local controller register layout.

## Integration Points
It integrates the SoC local interrupt controller with ARM timer, IPI mailbox, GPU IRQ routing, PMU interrupts, and generic IRQ handling.

## Risks
Per-CPU register layout is compact; using wrong offsets or bit positions can route interrupts to the wrong CPU or confuse FIQ versus IRQ enables.

## Test/Build Signals
Tests should cover per-CPU timer interrupts, mailbox IPIs, GPU IRQ routing, PMU interrupt enable/disable, and pending-bit decoding.
