# Research: sources/linux/drivers/mfd/lp8788-irq.c

## Purpose
`lp8788-irq.c` implements the LP8788 interrupt controller used by the LP8788 MFD core. It maps hardware interrupt bits into a linear IRQ domain and dispatches nested child interrupts from the parent IRQ line.

## Important APIs/Data Structures
`struct lp8788_irq_data` stores the parent `struct lp8788`, a mutex, the IRQ domain, and an `enabled[]` shadow array. Helper functions convert `enum lp8788_int_id` values to status/enable register offsets and masks. `lp8788_irq_chip` provides enable/disable and bus lock/unlock callbacks.

## Control Flow
`lp8788_irq_init()` ignores missing IRQs, allocates IRQ data, creates a linear firmware-node IRQ domain, initializes locking, and registers a threaded falling-edge parent IRQ. The handler bulk-reads three interrupt status registers, maps each set bit through the domain, and calls `handle_nested_irq()`. `lp8788_irq_exit()` frees the parent IRQ and removes the domain.

## Dependencies
The file depends on the core LP8788 register helpers from `lp8788.c`, Linux IRQ domains, nested IRQ handling, and interrupt IDs from `<linux/mfd/lp8788.h>`.

## Integration Points
`lp8788.c` calls `lp8788_irq_init()` before adding child devices and passes child IRQ resources that match the hardware interrupt IDs. Child drivers receive virtual IRQs through the MFD resource translation.

## Risks
`lp8788_irq_handler()` reports status bits regardless of `enabled[]`; masking is applied in hardware during sync unlock, so stale or unexpected status bits can still be handled if hardware reports them. Error handling during enable-register writes in `irq_bus_sync_unlock()` is ignored.

## Test/Build Signals
Build requires LP8788 MFD IRQ support. Runtime validation should check domain creation, parent IRQ request, child IRQ resource mapping, and interrupt masking/unmasking behavior under charger and RTC events.
