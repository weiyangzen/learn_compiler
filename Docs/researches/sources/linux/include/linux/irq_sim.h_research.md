# Research: sources/linux/include/linux/irq_sim.h

## Purpose
This header declares a framework for simulated IRQ domains. It lets drivers allocate IRQs that can be requested like real interrupts while being triggered from process context.

## Important APIs and Data Structures
`struct irq_sim_ops` provides optional `irq_sim_irq_requested()` and `irq_sim_irq_released()` callbacks. APIs include `irq_domain_create_sim()`, `devm_irq_domain_create_sim()`, `irq_domain_create_sim_full()`, `devm_irq_domain_create_sim_full()`, and `irq_domain_remove_sim()`.

## Control Flow
A driver creates a simulated irq domain with a firmware node and IRQ count, optionally receives request/release notifications for each hardware IRQ, and removes the domain when done. Devres variants tie lifetime to a device.

## Dependencies
The header depends on device, fwnode, and IRQ domain infrastructure.

## Integration Points
It integrates with test, GPIO, and virtual-device code that wants normal `request_irq()` behavior without physical interrupt-controller hardware.

## Risks
Because simulated IRQs can be enqueued from process context, users must not assume hardirq context. Domain removal must happen after consumers release requested IRQs.

## Test/Build Signals
Tests should cover managed and unmanaged creation, request/release callbacks, IRQ enqueue behavior, and domain removal after active mappings.
