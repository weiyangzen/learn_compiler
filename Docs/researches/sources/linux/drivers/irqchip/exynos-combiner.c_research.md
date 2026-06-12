# Research: sources/linux/drivers/irqchip/exynos-combiner.c

## Purpose
This file implements Samsung Exynos combiner interrupt support, where groups of eight hardware interrupts are combined and cascaded into parent IRQ lines.

## Important APIs/data structures
Key structures and globals are `struct combiner_chip_data`, `combiner_data`, `combiner_irq_domain`, `combiner_chip`, and `combiner_irq_domain_ops`. Important routines include `combiner_mask_irq()`, `combiner_unmask_irq()`, `combiner_handle_cascade_irq()`, `combiner_irq_domain_xlate()`, `combiner_irq_domain_map()`, `combiner_init()`, `combiner_suspend()`, `combiner_resume()`, and `combiner_of_init()`.

## Control flow
OF init maps the combiner registers, determines group count, allocates per-group data, creates a linear irqdomain, initializes each combiner group, and installs chained handlers for parent IRQs. At runtime the chained handler reads group status, finds pending bits, and dispatches child IRQs through the domain. Mask and unmask update enable-clear/set registers. Syscore suspend saves enable state and resume restores it.

## Dependencies
The file depends on MMIO, OF address/IRQ parsing, IRQ domains, chained IRQ helpers, spinlocks, syscore operations, and generic Linux interrupt APIs.

## Integration points
`IRQCHIP_DECLARE(exynos4210_combiner, "samsung,exynos4210-combiner", ...)` registers early device-tree initialization. Parent IRQ lines are integrated through chained handlers, and child interrupt consumers use the combiner irqdomain.

## Risks
Group indexing and parent IRQ mapping must match device tree. Shared register locking protects enable updates, and suspend/resume must preserve masks. A wrong `max_nr` or status-bit calculation can lose or misroute interrupts.

## Test/build signals
Build is controlled by `CONFIG_EXYNOS_IRQ_COMBINER`. Runtime signals include successful OF init, irqdomain creation, cascaded parent handlers, child interrupt delivery, and interrupt mask restoration after suspend/resume.
