# Research: sources/linux/drivers/irqchip/irq-sun6i-r.c

## Purpose
This file implements the Allwinner R_INTC controller for wakeup/NMI handling on A31/H6-class SoCs. It wraps a parent GIC domain, adds NMI trigger control and wake-source programming, and supports muxed wake IRQs during suspend/shutdown.

## Important APIs/Data Structures
`struct sun6i_r_intc_variant` describes the first mux IRQ, mux count, and valid mux bitmap. Global bitmaps track enabled top-level wake IRQs, enabled mux wake bits, and valid mux bits. Two irqchips are defined: `sun6i_r_intc_nmi_chip` for the special NMI latch and `sun6i_r_intc_wakeup_chip` for pass-through wake-capable IRQs.

## Control Flow
Initialization parses the NMI parent interrupt, records its hwirq, seeds wake bitmaps from variant data, maps registers, creates a hierarchical domain, registers syscore suspend/resume/shutdown hooks, acks the NMI, and enables only normal-operation NMI routing. Domain allocation translates old two-cell NMI bindings or GIC-like three-cell bindings, allocates parent IRQs, and installs the NMI or wakeup chip. Suspend writes wake bitmaps to enable/mux registers; resume returns to NMI-only operation.

## Dependencies
The driver depends on OF IRQ parsing, parent irqdomain hierarchy, GIC binding constants, syscore PM hooks, bitmap helpers, and parent irqchip operations.

## Integration Points
Compatible strings are `allwinner,sun6i-a31-r-intc` and `allwinner,sun50i-h6-r-intc`. It uses the parent GIC domain and provides wakeup-aware child IRQs to downstream consumers.

## Risks
NMI level handling defers ack through `chip_data`, especially for oneshot/masked paths. Wake capability is limited by direct IRQ and mux-valid bitmaps; unsupported wake requests return `-EPERM`. `hwirq + nr_irqs > SUN6I_NR_MUX_BITS` bounds checking is conservative for the full hardware space.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE`. Runtime validation should include NMI edge/level modes, wake enable/disable, suspend/resume register contents, and both A31 and H6 mux variants.
