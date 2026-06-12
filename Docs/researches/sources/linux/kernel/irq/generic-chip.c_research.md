# Research: sources/linux/kernel/irq/generic-chip.c

## Purpose
Implements reusable IRQ chip callbacks and allocation/setup helpers for simple memory-mapped interrupt controllers.

## Important APIs/data structures
Public callbacks include `irq_gc_mask_disable_reg()`, `irq_gc_mask_set_bit()`, `irq_gc_mask_clr_bit()`, `irq_gc_unmask_enable_reg()`, `irq_gc_ack_set_bit()`, `irq_gc_ack_clr_bit()`, `irq_gc_mask_disable_and_ack_set()`, `irq_gc_eoi()`, and `irq_gc_set_wake()`. Setup APIs include `irq_alloc_generic_chip()`, `irq_domain_alloc_generic_chips()`, `irq_domain_remove_generic_chips()`, `__irq_alloc_domain_generic_chips()`, `irq_get_domain_generic_chip()`, `irq_generic_chip_ops`, `irq_setup_generic_chip()`, `irq_setup_alt_chip()`, and `irq_remove_generic_chip()`.

## Control flow
Generic callbacks compute the interrupt mask from `irq_data`, lock the generic chip, update cached mask/wake state, and write controller registers. Allocation initializes `struct irq_chip_generic` and one or more `irq_chip_type` entries. Domain allocation attaches a `struct irq_domain_chip_generic` to the domain and creates per-chip generic structures. Mapping chooses the chip for a hardware IRQ, initializes mask caches on first use, sets chip data/handler, and applies status flags. PM syscore callbacks walk the global chip list for suspend/resume/shutdown hooks.

## Dependencies
Depends on MMIO accessors, irqdomain, descriptor/chip setters, raw spinlocks, syscore ops, and `internals.h`. Optional big-endian register access is selected by generic-chip flags.

## Integration points
Used by IRQ controller drivers that can be described with register offsets and standard mask/ack/eoi operations. Devres wrappers in `devres.c` manage allocation/setup lifetime.

## Risks
Generic chips handle up to 32 interrupts per chip mask and assume register semantics match the selected helper. Incorrect mask-cache initialization or bit polarity can disable or storm interrupts. Global list membership must be balanced by removal to keep PM callbacks safe.

## Test/build signals
Built under `CONFIG_GENERIC_IRQ_CHIP`. Signals include correct domain map/unmap, register writes during mask/unmask/ack/eoi, wake-mask behavior, and PM suspend/resume callbacks for registered generic chips.
