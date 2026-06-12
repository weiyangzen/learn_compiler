# Research: sources/linux/drivers/irqchip/irq-omap-intc.c

## Purpose
This file implements the OMAP2/OMAP3/DM814x/DM816x/AM33xx INTC interrupt controller. It provides top-level IRQ dispatch, generic-chip masking, legacy and OF domain setup paths, idle/suspend helpers, and context save/restore.

## Important APIs/Data Structures
`struct omap_intc_regs` stores saved sysconfig, protection, idle, threshold, ILR, and MIR registers. Global state includes `domain`, `omap_irq_base`, `omap_nr_pending`, and `omap_nr_irqs`. Generic chips use MIR clear/set registers for enable/disable and `omap_mask_ack_irq()` for ack.

## Control Flow
`intc_of_init()` chooses 96 or 128 interrupts depending on compatible, calls `omap_init_irq()`, then installs `omap_intc_handle_irq()`. Initialization selects legacy domains for OMAP2/3 due to DMA constraints, otherwise creates a linear OF domain, soft-resets the controller, allocates generic chips, and enables register protection. The IRQ handler reads `INTC_SIR`, detects spurious values, acknowledges and counts them, otherwise forwards the active IRQ. Save/restore helpers snapshot and restore INTC register context, and idle helpers adjust autoidle/turbo settings for errata.

## Dependencies
It depends on OF address parsing, irqdomain generic chip support, ARM exception handling, OMAP irqchip public helpers, MMIO accessors, and legacy IRQ descriptor allocation.

## Integration Points
`IRQCHIP_DECLARE` registers `"ti,omap2-intc"`, `"ti,omap3-intc"`, `"ti,dm814-intc"`, `"ti,dm816-intc"`, and `"ti,am33xx-intc"`. Other OMAP platform code can call exported context and idle helpers.

## Risks
The legacy path is retained for OMAP2/3 due to old DMA dependencies, so behavior differs by compatible. Spurious IRQ handling relies on documented SIR mask bits and increments `irq_err_count`. Context restore comments note MIRs are also handled with PRCM registers, so restore ordering matters.

## Test/Build Signals
Signals include revision print after soft reset, correct 96/128 IRQ sizing, generic chip mask/unmask through MIR registers, spurious IRQ reports only once, and context save/restore preserving ILR/MIR state.
