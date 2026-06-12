# Research: sources/linux/drivers/irqchip/irq-al-fic.c

## Purpose
This file implements Amazon Annapurna Labs Fabric Interrupt Controller support, mapping 32 fabric interrupt sources behind a parent interrupt.

## Important APIs/data structures
The hardware definitions cover cause, set-cause, mask, and control registers. Driver state is `struct al_fic`, with mode tracked by `enum al_fic_state`. Important routines include `al_fic_set_trigger()`, `al_fic_irq_set_type()`, `al_fic_irq_handler()`, `al_fic_irq_retrigger()`, `al_fic_register()`, `al_fic_wire_init()`, and `al_fic_init_dt()`.

## Control flow
Device-tree init maps registers and either wires the controller under a parent interrupt or initializes it for MSI-X masking behavior. Registration creates a linear irqdomain, installs generic IRQ chip state, and configures masking/trigger behavior. The chained handler reads pending causes, filters unmasked sources, and dispatches child IRQs. Type changes update trigger control bits; retrigger writes set-cause.

## Dependencies
The driver depends on bitfield helpers, OF address/IRQ parsing, irqdomains, generic IRQ chip support, chained IRQ helpers, modules metadata, and MMIO accessors.

## Integration points
`IRQCHIP_DECLARE(al_fic, "amazon,al-fic", al_fic_init_dt)` provides DT-based initialization. The controller integrates as a cascaded interrupt domain and can cooperate with MSI-X masking semantics through control bits.

## Risks
Trigger type programming affects shared control state and must match hardware capabilities. Chained-handler pending/mask filtering must avoid dispatching disabled sources. Incorrect distinction between wire and MSI-X state can leave interrupts masked or level-triggered incorrectly.

## Test/build signals
Build uses `CONFIG_AL_FIC`. Runtime signals include OF match, irqdomain creation for 32 lines, parent interrupt dispatch, set-type operations, retrigger behavior, and no spurious interrupts when sources are masked.
