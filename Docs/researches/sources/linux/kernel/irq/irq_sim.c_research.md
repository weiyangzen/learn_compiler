# Research: sources/linux/kernel/irq/irq_sim.c

## Purpose
Implements a software interrupt simulator irq_domain for tests and drivers that need controllable synthetic IRQ lines.

## Important APIs/data structures
`struct irq_sim_work_ctx` stores irq_work, IRQ count, pending bitmap, domain, optional callbacks, and user data. `struct irq_sim_irq_ctx` stores enabled state and a backpointer. Public APIs include `irq_domain_create_sim()`, `irq_domain_create_sim_full()`, `irq_domain_remove_sim()`, `devm_irq_domain_create_sim()`, and `devm_irq_domain_create_sim_full()`. The chip is `irq_sim_irqchip`.

## Control flow
Domain creation allocates work context, pending bitmap, and a linear irq_domain. Mapping allocates per-IRQ context, installs `irq_sim_irqchip`, chip data, and `handle_simple_irq`, then marks the IRQ no-request/no-auto-enable and no-probe. Setting pending state queues hard irq_work when the simulated line is enabled. The irq_work handler drains pending bits, resolves each hwirq to virq, and invokes `handle_simple_irq()`. Removal synchronizes irq_work, frees bitmap/context, and removes the domain.

## Dependencies
Depends on irqdomain, irq_work, bitmap allocation, simple IRQ flow handling, cleanup attributes, and optional `struct irq_sim_ops` callbacks for request/release notifications.

## Integration points
Useful for GPIO/simulator code and tests needing synthetic interrupt delivery. Devres wrappers bind simulator lifetime to a device.

## Risks
Pending state is ignored while an IRQ is masked/disabled. The work handler assumes mapped virqs exist for pending hwirqs. Callers must remove the domain only after users stop referencing simulated IRQs.

## Test/build signals
Built under `CONFIG_IRQ_SIM`. Signals include successful domain creation, edge-only trigger type acceptance, pending-state delivery through irq_work, request/release callback invocation, and devres cleanup on device teardown.
