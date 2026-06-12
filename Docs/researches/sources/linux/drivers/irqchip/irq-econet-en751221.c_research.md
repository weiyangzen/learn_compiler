# Research: sources/linux/drivers/irqchip/irq-econet-en751221.c

## Purpose
`irq-econet-en751221.c` implements the EcoNet EN751221 interrupt controller, including a DT-described "shadow interrupt" mechanism that lets selected interrupts behave as per-CPU lines on a two-VPE MIPS system.

## Important APIs/Data Structures
- `econet_intc` stores the MMIO base and per-hwirq shadow metadata.
- `interrupt_shadows[]` marks normal, shadow, and per-CPU target interrupts.
- `econet_chmask()` chooses the real or shadow hwirq to mask based on CPU.
- `econet_intc_from_parent()` is the chained parent handler.
- `get_shadow_interrupts()` parses `econet,shadow-interrupts`.

## Control Flow
Initialization parses shadow pairs, maps the parent IRQ, reserves and maps registers, masks all sources, creates a 40-entry linear domain, and installs a chained parent handler. Runtime handling reads both pending registers and dispatches all pending bits. Mapping rejects hwirqs that are shadow-only; hwirqs with shadows use `handle_percpu_devid_irq`, while normal hwirqs use level flow.

## Dependencies
The driver depends on OF address/IRQ parsing, chained IRQs, MIPS CPU identity for VPE selection, irq domains, and cleanup helpers.

## Integration Points
Compatible `econet,en751221-intc` selects this chained controller. The `econet,shadow-interrupts` property defines pairs of target and shadow hwirqs.

## Risks
Shadow configuration errors can silently leave interrupts non-per-CPU after logging. `shadow > IRQ_COUNT` should likely be `>= IRQ_COUNT`, so hwirq 40 may pass validation incorrectly. Direct manipulation of shadow hwirqs is guarded but still indicates DT misuse.

## Test/Build Signals
Runtime signals include successful parent chaining, no shadow mapping errors for child interrupts, correct masking on VPE0 versus VPE1, and no spurious parent interrupts when pending registers are empty.
