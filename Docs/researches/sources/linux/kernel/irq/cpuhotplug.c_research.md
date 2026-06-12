# Research: sources/linux/kernel/irq/cpuhotplug.c

## Purpose
Migrates interrupts away from an outgoing CPU and restores managed interrupt affinity when CPUs come online.

## Important APIs/data structures
Public APIs are `irq_migrate_all_off_this_cpu()` and `irq_affinity_online_cpu()`. Helpers include `irq_needs_fixup()`, `migrate_one_irq()`, `hk_should_isolate()`, and `irq_restore_affinity_of_irq()`. It manipulates `irq_data` affinity, effective affinity, pending masks, and managed-shutdown state.

## Control flow
During CPU offline, `irq_migrate_all_off_this_cpu()` iterates active IRQs, locks each descriptor, and calls `migrate_one_irq()`. That function skips per-CPU or stopped IRQs, completes pending move cleanup, chooses a pending or current affinity mask, shuts down managed interrupts with no online targets, or calls `irq_do_set_affinity()` to move to online CPUs, possibly breaking affinity when necessary. During CPU online, `irq_affinity_online_cpu()` scans active IRQs and restarts or retargets managed IRQs whose affinity includes the new CPU.

## Dependencies
Depends on SMP, generic IRQ migration, descriptor iteration, affinity helpers from `internals.h`, housekeeping CPU isolation, irqchip `irq_set_affinity`, and managed IRQ state bits.

## Integration points
Called by CPU hotplug paths and tested by `irq_test.c`. Works with affinity notification work when affinity is forcibly broken.

## Risks
Incorrect effective affinity can leave IRQs targeting offline CPUs. Managed interrupts with no online targets are intentionally shut down, so restart handling must be correct. Chips that cannot move in process context require masking around migration.

## Test/build signals
Built under `CONFIG_GENERIC_IRQ_MIGRATION`. Signals include successful CPU offline without IRQs left on the dying CPU, managed IRQ shutdown/restart behavior, KUnit `irq_cpuhotplug_test`, and warning-free affinity fixups.
