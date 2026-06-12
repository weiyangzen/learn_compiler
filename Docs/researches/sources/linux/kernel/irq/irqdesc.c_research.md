# Research: sources/linux/kernel/irq/irqdesc.c

## Purpose
Manages IRQ descriptors: allocation, initialization, lookup, sysfs/debugfs/proc registration, descriptor locking, generic IRQ dispatch by number/domain, and interrupt statistics.

## Important APIs/data structures
Core state includes `struct irq_desc`, `nr_irqs`, `sparse_irq_lock`, and the sparse descriptor maple tree or fixed `irq_desc[]` array. Public APIs include `irq_to_desc()`, `irq_get_nr_irqs()`, `irq_set_nr_irqs()`, `early_irq_init()`, `generic_handle_irq()`, `generic_handle_irq_safe()`, domain dispatch helpers, `irq_free_descs()`, `__irq_alloc_descs()`, `irq_get_next_irq()`, `__irq_get_desc_lock()`, `__irq_put_desc_unlock()`, `irq_set_percpu_devid()`, and IRQ statistics helpers.

## Control flow
Early init sets default affinity, determines/preallocates descriptor count, allocates descriptors, and calls architecture early IRQ init. Descriptor initialization allocates per-CPU stats and masks, sets default chip to `no_irq_chip`, handler to `handle_bad_irq`, disabled/masked state, locks, wait queues, and resend state. Dynamic allocation finds a free range, expands `nr_irqs` if allowed, initializes descriptors, and registers sysfs/debugfs/proc entries. Freeing unregisters external views, deletes the descriptor from the lookup structure, and frees through RCU/kobject paths for sparse IRQs. Generic dispatch resolves a descriptor and invokes its flow handler, with safe variants disabling local IRQs.

## Dependencies
Depends on sparse IRQ or fixed descriptor configuration, maple tree, sysfs, irqdomain, debugfs/proc hooks, cpumask allocation, RCU, kobjects, lockdep, and architecture hooks such as `arch_probe_nr_irqs()` and `arch_early_irq_init()`.

## Integration points
This is the descriptor backbone used by chip flow handlers, request management, irqdomain mapping, IPI, generic-chip, debugfs, procfs, and statistics consumers.

## Risks
Descriptor lifetime is subtle: sparse descriptors are RCU/kobject freed because readers may hold references through proc/sysfs/stat paths. Allocation must validate affinity masks and preserve managed IRQ flags. Dispatch from wrong context can fail when `IRQD_HANDLE_ENFORCE_IRQCTX` is set. The sparse free-area path is central to dynamic IRQ allocation correctness.

## Test/build signals
Always part of core IRQ build. Signals include boot `NR_IRQS` print, successful descriptor allocation/free, sysfs `/sys/kernel/irq` entries when enabled, debugfs entries when enabled, correct `kstat_irqs` counts, and KUnit coverage from `irq_test.c`.
