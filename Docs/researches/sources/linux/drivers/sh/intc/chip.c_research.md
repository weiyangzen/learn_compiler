# Research: sources/linux/drivers/sh/intc/chip.c

## Purpose
Defines the `irq_chip` implementation for SH INTC interrupts, including mask/unmask, mask-ack, priority updates, trigger-type programming, and optional SMP affinity.

## Important APIs/Data Structures
The central object is `struct irq_chip intc_irq_chip`. Important helpers are `_intc_enable`, `intc_enable`, `intc_disable`, `intc_mask_ack`, `intc_set_priority`, `intc_set_type`, and `intc_find_irq`.

## Control Flow
Enable walks all relevant register copies for the IRQ, checks CPU affinity on SMP, writes the enable value through the internal function tables, and enables optional balancing. Disable reverses balancing and writes disable values. Mask-ack disables the IRQ and, when an ack handle exists, writes all ones except the target bit to clear the source. Priority lookup finds the IRQ in the sorted priority table and writes the secondary priority handle if available. Trigger type converts Linux IRQ type flags into INTC sense values and programs the matching sense register.

## Dependencies
Depends on internal packed handles, per-controller descriptors, register access tables, IRQ core APIs, cpumasks on SMP, bsearch, and optional balancing hooks.

## Integration Points
`core.c` copies this chip template into each registered controller descriptor. IRQ descriptors receive chip data containing the primary mask/priority handle and call these callbacks through the generic IRQ subsystem.

## Risks
Trigger-type support is constrained by CPU subtype and compiled tables. Priority writes reject levels that do not fit the hardware field width. Ack writes are width-specific and `BUG()` on unsupported packed functions. SMP affinity affects which per-CPU register instances are touched.

## Test/Build Signals
Build base INTC with and without SMP. Runtime coverage should include enable/disable, IRQ ack, priority changes, edge/level trigger programming, affinity updates, and balancing interactions when enabled.
