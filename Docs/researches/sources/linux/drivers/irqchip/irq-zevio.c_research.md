# Research: sources/linux/drivers/irqchip/irq-zevio.c

## Purpose
This file implements the TI-Nspire classic/Zevio interrupt controller as a root interrupt controller with 32 IRQ sources.

## Important APIs/Data Structures
Global `zevio_irq_domain` and `zevio_irq_io` hold singleton state. Generic irqchip support provides mask/unmask through enable/disable registers. `zevio_irq_ack()` acknowledges by reading the reset register through generic chip register metadata.

## Control Flow
OF init maps MMIO, disables inversion, disables sticky interrupts, sets all priorities to highest, initializes both IRQ and FIQ register blocks, creates a 32-entry linear domain, allocates a generic chip, configures ack/mask/unmask registers, installs the root handler, and logs controller initialization. The root handler loops while `IO_STATUS` is nonzero, reads `IO_CURRENT`, and dispatches that hwirq.

## Dependencies
The driver depends on OF MMIO mapping, ARM root IRQ handling, generic irqchip helpers, irqdomain, and direct MMIO access.

## Integration Points
Compatible string is `lsi,zevio-intc`. It is a singleton root controller and does not integrate with a parent domain.

## Risks
The init path uses `BUG_ON` for MMIO/domain/generic-chip failures. Singleton checks return `-EBUSY` on repeated init. Ack-by-read semantics must match hardware reset behavior.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE`. Runtime validation includes root handler dispatch, generic chip mask/unmask register effects, and priority/inversion/sticky setup.
