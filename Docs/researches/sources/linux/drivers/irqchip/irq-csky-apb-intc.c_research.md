# Research: sources/linux/drivers/irqchip/irq-csky-apb-intc.c

## Purpose
This file implements C-SKY APB interrupt controllers, covering the GX6605S variant, a simple 64-line CK controller, and a dual 128-line CK controller.

## Important APIs/Data Structures
The driver uses global `reg_base`, `root_domain`, and `nr_irq`. Generic IRQ chips are configured per 32-line bank by `ck_set_gc()`. Channel routing is initialized through `setup_irq_channel()` using variant-specific magic values.

## Control Flow
Common init rejects non-root usage, maps registers, creates a linear generic-chip domain, and allocates 32-line chips. Variant init disables enables, configures mask registers or controller enable bits, sets up channel source tables, assigns generic-chip mask/unmask callbacks, and installs the root handler. Handlers loop over high then low pending words, dispatching the highest set bit and retrying until clear.

## Dependencies
It depends on OF irqchip init, generic IRQ chips, C-SKY root IRQ handling, and optional DT property `csky,support-pulse-signal` for pulse-aware unmask behavior.

## Integration Points
It binds `csky,gx6605s-intc`, `csky,apb-intc`, and `csky,dual-apb-intc`. The dual variant extends `nr_irq` and configures an additional register block at `CK_INTC_DUAL_BASE`.

## Risks
The global `nr_irq` is mutated by the dual init path, so only one instance/variant is expected. Pulse-signal support clears an IFR register derived from the mask offset. The handlers prioritize higher-numbered bits due to `__fls()`.

## Test/Build Signals
Runtime signals include successful root-domain creation, disabled startup enable registers, channel table programming, correct handling of 64 or 128 interrupt sources, and pulse-mode lines clearing held pending state on unmask.
