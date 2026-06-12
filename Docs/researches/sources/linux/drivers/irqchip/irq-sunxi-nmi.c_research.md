# Research: sources/linux/drivers/irqchip/irq-sunxi-nmi.c

## Purpose
This file implements a one-line Allwinner system-control NMI interrupt controller for several SoC register layouts. It exposes the NMI as a child irqdomain with generic-chip support and a chained parent handler.

## Important APIs/Data Structures
`struct sunxi_sc_nmi_data` provides per-variant control, pending, and enable register offsets plus an optional enable reset value. Two generic chip types are configured: one for level IRQs with fasteoi behavior and one for edge IRQs with edge handler behavior. `sunxi_sc_nmi_set_type()` programs source type bits.

## Control Flow
Variant init calls `sunxi_sc_nmi_irq_init()`, which creates a one-entry linear domain, allocates generic chips, maps the parent IRQ, maps MMIO, configures chip-type callbacks/register offsets, disables active interrupts, clears pending NMI, and chains the parent handler. The chained handler directly dispatches child hwirq 0.

## Dependencies
The driver depends on OF IRQ/address helpers, generic irqchip infrastructure, chained IRQ handling, and variant register-layout constants.

## Integration Points
Compatibles include `allwinner,sun6i-a31-sc-nmi`, `allwinner,sun7i-a20-sc-nmi`, `allwinner,sun9i-a80-nmi`, and `allwinner,sun55i-a523-nmi`. Downstream users see a one-interrupt domain.

## Risks
Unsupported multiple trigger mode combinations return `-EBADR`. Variant register offsets differ; wrong compatible selection breaks enable or pending handling. The sun55i variant uses a nonzero disable value (`BIT(31)`), so generic assumptions about zero-disabled state would be wrong.

## Test/Build Signals
Build signal is a set of early `IRQCHIP_DECLARE` entries. Runtime checks should cover trigger changes, pending clear, parent chained dispatch, and each variant's register offset table.
