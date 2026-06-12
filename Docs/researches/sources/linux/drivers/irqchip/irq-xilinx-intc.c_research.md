# Research: sources/linux/drivers/irqchip/irq-xilinx-intc.c

## Purpose
This file implements the Xilinx interrupt controller for XPS/OPB INTC variants. It supports root and cascaded operation, edge/level source selection, and runtime detection of big-endian register access.

## Important APIs/Data Structures
`struct xintc_irq_chip` stores MMIO base, root domain, edge interrupt mask, and number of inputs. `intc_dev` implements enable/unmask, disable/mask, ack, and mask-ack. `xintc_irq_domain_ops` maps one/two-cell interrupt specifiers and selects edge or level handlers from `xlnx,kind-of-intr`.

## Control Flow
OF init allocates state, maps registers, reads `xlnx,num-intr-inputs` and optional `xlnx,kind-of-intr`, disables and acknowledges all sources, enables master hardware, detects endian mode by reading MER, creates the linear domain, and either chains a parent IRQ or installs the root handler/default domain. Handlers repeatedly read IVR until `SPURIOUS_IRQ` and dispatch hwirqs.

## Dependencies
The driver depends on OF properties, irqdomain, chained IRQ handling, root IRQ handler setup, static jump labels for endian selection, and direct MMIO access.

## Integration Points
Compatible strings are `xlnx,xps-intc-1.00.a` and `xlnx,opb-intc-1.00.c`. The controller can be primary or child depending on whether a parent node exists.

## Risks
`BUG_ON(!irqc->base)` makes missing MMIO fatal. Edge mask width is `u32`, so large `nr_irq` values need careful firmware validation. Level IRQ unmask acks first due to hardware behavior, which may surprise generic users.

## Test/Build Signals
Build signal is early `IRQCHIP_DECLARE`. Runtime validation includes endian detection, edge/level mapping from `kind-of-intr`, root/cascaded modes, and spurious IVR termination.
