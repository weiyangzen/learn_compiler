# Research: sources/linux/drivers/irqchip/irq-sun4i.c

## Purpose
This file implements the legacy Allwinner sun4i/suniv top-level interrupt controller. It is a root interrupt controller with 96 interrupt sources and a custom exception entry handler.

## Important APIs/Data Structures
`struct sun4i_irq_chip_data` stores the MMIO base, irq domain, and variant-specific enable/mask register offsets. `sun4i_irq_chip` provides EOI-as-ack for ENMI and mask/unmask via enable registers. `sun4i_irq_ops` maps one-cell hwirqs to `handle_fasteoi_irq`.

## Control Flow
Variant init allocates global chip data, selects register offsets, and calls `sun4i_of_init()`. Initialization maps registers, disables all interrupts, unmasks controller mask registers, clears pending bits, enables protection mode, configures NMI control, creates the linear domain, and installs `sun4i_handle_irq()`. The handler reads the vector register, special-cases hwirq 0 ambiguity, dispatches each vector through the domain, and loops until no vector remains.

## Dependencies
The driver depends on OF MMIO mapping, root IRQ handler registration, irqdomain linear mapping, and ARM exception IRQ entry support.

## Integration Points
Compatible strings are `allwinner,sun4i-a10-ic` and `allwinner,suniv-f1c100s-ic`. It is a primary interrupt controller and does not allocate a parent domain.

## Risks
Global singleton state means only one such controller is supported. Hwirq 0 has ambiguous vector semantics and requires a pending-register check. All register accesses are direct and non-locked, consistent with root-controller use but sensitive to ordering.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE`. Runtime validation includes booting as root IRQ handler, dispatching hwirq 0 ENMI, and verifying variant register offsets for sun4i versus suniv.
