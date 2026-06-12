# Research: sources/linux/arch/x86/kernel/apic/vector.c

## Purpose
`vector.c` manages x86 interrupt-vector allocation and migration for LAPIC-delivered interrupts. It provides the x86 vector irqdomain, owns per-IRQ APIC routing metadata, coordinates vector reservations/managed IRQs, handles CPU hotplug vector cleanup, and exposes the LAPIC irqchip used by MSI/IO-APIC parent domains.

## Important APIs/data structures
- `struct apic_chip_data`: per-IRQ vector state (`vector`, `cpu`, previous vector/CPU, move flags, reservation/managed flags, `irq_cfg`).
- Global infrastructure: `x86_vector_domain`, `vector_lock`, `vector_searchmask`, `vector_matrix`, `lapic_controller`.
- Allocation/config APIs:
  - `init_irq_alloc_info()`, `copy_irq_alloc_info()`
  - `irqd_cfg()`, `irq_cfg()`
  - `assign_irq_vector_policy()`, `assign_vector_locked()`, `assign_managed_vector()`, `reserve_irq_vector()`
  - `x86_vector_alloc_irqs()`, `x86_vector_activate()`, `x86_vector_deactivate()`, `x86_vector_free_irqs()`
- Migration/cleanup APIs:
  - `chip_data_update()`, `clear_irq_vector()`, `vector_schedule_cleanup()`, `irq_complete_move()`, `apic_force_complete_move()`, `lapic_can_unplug_cpu()`
- Boot/hotplug helpers:
  - `arch_probe_nr_irqs()`, `arch_early_irq_init()`
  - `lapic_assign_legacy_vector()`, `lapic_update_legacy_vectors()`, `lapic_assign_system_vectors()`
  - `lapic_online()`, `lapic_offline()`

## Control flow
- `arch_early_irq_init()` creates the root vector irqdomain, allocates the search mask and vector matrix, and then kicks early IO-APIC init.
- IRQ allocation attaches an `apic_chip_data` to each IRQ, chooses legacy preassigned vectors or reservation policy, and records whether the IRQ is managed or reservation-capable.
- Activation either assigns a real vector immediately, uses managed shutdown vectors, or converts a reservation into a concrete vector when the IRQ starts.
- Affinity changes and reassignments run under `vector_lock`; when an IRQ moves, `chip_data_update()` leaves the old vector behind as `prev_vector` until cleanup can safely free it.
- On interrupt acknowledgement, `irq_complete_move()`/`vector_schedule_cleanup()` eventually free the old vector after the new target takes the interrupt.
- CPU hotplug uses `lapic_online()` to install legacy-vector descriptors on all CPUs and `lapic_offline()` to flush pending cleanup and offline the vector matrix.

## Dependencies
- Depends on APIC driver callbacks for destination-ID computation and vector bitmap updates (`apic->calc_dest_apicid()`, `apic_update_vector()`).
- Uses irq-matrix allocator infrastructure, generic irqdomain/core APIs, legacy PIC data, tracepoints, and IO-APIC state via `io_apic_irqs`.
- MSI composition delegates to `__irq_msi_compose_msg()` in `apic.c`.

## Integration points
- Parent domain for PCI MSI and for IO-APIC IRQ domains when interrupt remapping is not interposed.
- `io_apic.c` relies on `irqd_cfg()`, `irq_complete_move()`, and the vector-domain parent relationship.
- `msi.c` uses vector-lock helpers, vector-domain identity, and vector-pending checks during MSI affinity updates.

## Risks
- Vector migration is concurrency-sensitive; the combination of `move_in_progress`, `prev_vector`, cleanup timers, and CPU hotplug is explicitly guarding against stale vectors and lost interrupts.
- Vector exhaustion can break requested affinity and force warnings.
- Legacy IRQ handling is special-cased throughout to preserve PIC/IO-APIC interoperability, especially for the timer and cascade IRQ.

## Test/build signals
- Config-sensitive behavior depends heavily on `CONFIG_SMP`, `CONFIG_HOTPLUG_CPU`, `CONFIG_PCI_MSI`, and `CONFIG_GENERIC_IRQ_DEBUGFS`.
- Rich tracepoints and warning paths (`trace_vector_*`, affinity-broken warnings, cleanup/offline warnings) are the main runtime observability signals.
- `late_initcall(print_ICs)` in this file dumps PIC/LAPIC/IO-APIC state when verbosity is enabled, which is useful for manual validation.
