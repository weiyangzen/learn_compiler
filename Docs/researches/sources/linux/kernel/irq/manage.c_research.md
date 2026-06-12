# Research: sources/linux/kernel/irq/manage.c

## Purpose
`manage.c` implements the driver-facing interrupt management API: request/free, enable/disable, synchronization, affinity, threaded IRQs, wakeup control, NMI setup, percpu IRQ setup, and irqchip state access. It is the main bridge between device drivers, IRQ descriptors, IRQ chips, power management, `/proc`, and domain activation.

## Important APIs/Data Structures
- Synchronization APIs: `synchronize_hardirq()`, `synchronize_irq()`, and internal `__synchronize_irq()` wait for hard handlers, threaded handlers, pending IRQ work, and optionally chip active state.
- SMP affinity APIs: `irq_set_affinity()`, `irq_force_affinity()`, `irq_update_affinity_desc()`, `irq_set_affinity_notifier()`, `irq_setup_affinity()`, and `irq_set_vcpu_affinity()`.
- Enable/disable and wake APIs: `disable_irq_nosync()`, `disable_irq()`, `disable_hardirq()`, `enable_irq()`, NMI wrappers, and `irq_set_irq_wake()`.
- Request/free APIs: `request_threaded_irq()`, `request_any_context_irq()`, `request_nmi()`, `free_irq()`, `free_nmi()`, `request_percpu_irq_affinity()`, `request_percpu_nmi()`, `free_percpu_irq()`, `free_percpu_nmi()`.
- Threading internals use `struct irqaction`, `IRQTF_*` thread flags, `desc->threads_active`, `desc->threads_oneshot`, `desc->wait_for_threads`, forced secondary actions, and kthreads named `irq/<irq>-<name>`.
- State APIs: `irq_get_irqchip_state()`, `irq_set_irqchip_state()`, `irq_has_action()`, and `irq_check_status_bit()`.

## Control Flow
Requesting a normal IRQ validates flags, descriptor availability, shareability, and handler requirements, allocates an `irqaction`, obtains irqchip PM, then `__setup_irq()` serializes with `desc->request_mutex`, chip bus locks, and `desc->lock`. Setup may force thread handlers, create kthreads, request chip resources for the first action, validate sharing flags, assign oneshot masks, set trigger type, activate the IRQ domain, configure percpu/no-debug/no-balance state, start the IRQ unless no-auto-enable applies, register PM and proc entries, and wake IRQ threads until they report ready. Freeing removes the matching action under the same serialization, shuts down the line if it was the last action, unregisters proc entries, synchronizes hard and threaded handlers, stops kthreads, deactivates domain resources, releases chip resources, and drops module/PM references.

Affinity changes validate chip support, adjust managed interrupt masks for housekeeping CPUs, program the chip with online CPU masks unless forced, copy descriptor affinity on success, update effective affinity, notify IRQ threads to rebind themselves, and schedule optional notifier work. If a chip reports `-EBUSY`, generic pending affinity state may defer the move. Threaded IRQs sleep until `IRQTF_RUNTHREAD`, run the driver thread function, handle forced-thread bottom-half rules, clear oneshot masks, possibly wake secondary forced-thread actions, and wake waiters when active thread counts drop.

## Dependencies
This file depends on `internals.h` for descriptor locking helpers and low-level IRQ operations; `settings.h`-backed descriptor settings; irqdomain activation/deactivation; irqchip callbacks for affinity, wake, resources, NMI, state, and vCPU affinity; kthread/task-work APIs; CPU masks and housekeeping isolation; proc registration from `proc.c`; PM counters from `pm.c`; resend and IRQ work synchronization; and optional configs including SMP, forced threading, PREEMPT_RT, generic pending IRQ, and generic IRQ reservation.

## Integration Points
Device drivers primarily enter through `request_irq()`/`request_threaded_irq()`, wakeup setup, affinity setup, and free paths. Interrupt controller drivers provide chip callbacks consumed here. The IRQ domain layer is activated during request and deactivated after the final free. Power management accounting is updated with `irq_pm_install_action()` and `irq_pm_remove_action()`. Procfs visibility is added through `register_irq_proc()` and `register_handler_proc()`. CPU hotplug and vector-management code use affinity and percpu/NMI APIs.

## Risks
The locking order is central: `request_mutex`, chip bus lock, then `desc->lock`; violating it can deadlock with threaded handlers or chip bus callbacks. Shared IRQ flag mismatches, missing `dev_id`, and threaded IRQs without `IRQF_ONESHOT` are rejected to avoid unfreeable or storming interrupts. Affinity and activation are split; deactivated hierarchy chips may only store masks until activation. Forced threading rewrites handlers and can allocate secondary actions, making cleanup paths sensitive to partial setup failures. Wake-depth and disable-depth counters must remain balanced or interrupts can stay disabled, wake-capable, or unexpectedly enabled.

## Test/Build Signals
Compile signals vary with `CONFIG_SMP`, `CONFIG_IRQ_FORCED_THREADING`, `CONFIG_PREEMPT_RT`, `CONFIG_GENERIC_PENDING_IRQ`, and NMI/percpu support. Runtime signals include successful driver `request_irq()`/`free_irq()` cycles, no "Flags mismatch" or "Unbalanced enable" warnings, IRQ threads appearing and stopping cleanly, affinity changes reflected in `/proc/irq/*`, suspend wake counters balancing, and irqchip state calls succeeding for forwarded interrupt use cases.
