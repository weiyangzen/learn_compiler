# Research: sources/linux/drivers/irqchip/irq-orion.c

## Purpose
This file provides irqchip support for Marvell Orion SoC interrupt controllers: the main root controller and a cascaded bridge interrupt controller.

## Important APIs/data structures
- `orion_handle_irq()` is the root exception handler for the main controller.
- `orion_irq_init()` creates a linear domain backed by generic irq chips, one 32-bit bank per MMIO resource.
- `orion_bridge_irq_handler()` demultiplexes a parent IRQ into a bridge domain.
- `orion_bridge_irq_startup()` clears stale bridge status before unmasking.

## Control flow
The main init path counts MMIO resources, creates a domain sized at `num_chips * 32`, allocates generic chips, maps each resource, initializes mask callbacks, masks all sources, and installs `orion_handle_irq()`. The root handler walks each chip, intersects `IRQ_CAUSE` with the cached mask, and dispatches set bits. The bridge init path creates a separate generic-chip domain, maps one parent IRQ, sets ack/mask/unmask operations, clears status, and installs a chained handler.

## Dependencies
The code depends on OF address and IRQ parsing, `irq_generic_chip_ops`, raw MMIO access, ARM exception IRQ setup, and chained IRQ handling for the bridge.

## Integration points
The main controller is matched by `marvell,orion-intc`; the bridge controller is matched by `marvell,orion-bridge-intc`. The bridge consumes a parent IRQ and exposes child interrupts via its own irq domain, optionally sized by `marvell,#interrupts`.

## Risks
The main controller uses `panic()` for allocation or mapping failures, which is appropriate for a root interrupt controller but leaves no graceful fallback. MMIO regions are requested and mapped manually, so partial failures do not unwind earlier mappings. The bridge cause register asserts independent of mask state, making the startup ack important for avoiding stale edge events.

## Test/build signals
Build coverage requires OF irqchip and generic irq chip support. Runtime signals are a registered root handler for the main controller, all masks cleared at boot, bridge chained handler installation, and correct demultiplexing of multiple pending bits.
