# Research: sources/linux/kernel/irq/chip.c

## Purpose
Implements core IRQ chip and flow-handler operations: assigning chips/handlers, starting and stopping IRQs, masking/unmasking, handling level/edge/fasteoi/percpu/nested interrupts, CPU online/offline chip callbacks, and forwarding operations to parent chips in hierarchical domains.

## Important APIs/data structures
Public APIs include `irq_set_chip()`, `irq_set_irq_type()`, `irq_set_handler_data()`, `irq_set_msi_desc()`, `irq_set_chip_data()`, `irq_get_irq_data()`, `irq_startup()`, `irq_shutdown()`, `irq_disable()`, `mask_irq()`, `unmask_irq()`, flow handlers such as `handle_level_irq()`, `handle_edge_irq()`, `handle_fasteoi_irq()`, `handle_percpu_irq()`, and many `irq_chip_*_parent()` helpers. `chained_action` represents chained interrupt handlers.

## Control flow
Descriptor setup functions update `irq_data` fields under descriptor locks. Startup activates domains, invokes chip startup/enable callbacks, clears disabled/masked state, and optionally resends pending interrupts. Shutdown masks and deactivates started IRQs. Flow handlers enforce each interrupt style's protocol: level handlers mask/ack before dispatch, edge handlers loop pending events, fasteoi handlers dispatch then EOI, and percpu handlers run local chip callbacks and event dispatch. Parent helpers translate child `irq_data` to `parent_data` and invoke hierarchical chip callbacks.

## Dependencies
Depends on descriptor internals, irqdomain activation, resend logic, PM runtime, affinity and CPU hotplug state, `handle_irq_event()`, and chip callback contracts.

## Integration points
Central to all IRQ controller drivers and domain mappings. `generic-chip.c`, `irqdesc.c`, `ipi.c`, and driver-managed IRQ setup all rely on these exported helpers.

## Risks
Flow-handler ordering is hardware-sensitive; incorrect mask/ack/eoi ordering can lose interrupts or storm. Descriptor lock state must be correct around event handling. Hierarchical helpers require valid parent data. Managed interrupts and CPU hotplug paths require careful state transitions.

## Test/build signals
Core object is always built. Signals include KUnit coverage in `irq_test.c`, successful request/enable/disable/free cycles, correct interrupt counts, no spurious warnings, and correct behavior across suspend, CPU hotplug, and hierarchical irqchip configurations.
