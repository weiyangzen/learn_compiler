# Research: sources/linux/drivers/irqchip/irq-digicolor.c

## Purpose
This file implements the Conexant Digicolor SoC interrupt controller. It exposes 64 level interrupts through two 32-line generic chips and routes regular IRQs through a syscon-controlled channel.

## Important APIs/Data Structures
The driver uses global `digicolor_irq_domain`. `digicolor_set_gc()` configures each generic chip with enable and flag-clear registers plus generic ack/mask/unmask callbacks.

## Control Flow
Init maps controller registers, disables both 32-bit interrupt enable banks, obtains a syscon regmap, selects channel 1 regular IRQs by writing `UC_IRQ_CONTROL`, creates a 64-line domain, allocates generic chips, configures both banks, and installs the root handler. The handler repeatedly reads low then high status and dispatches the first set bit.

## Dependencies
It depends on OF mapping, generic IRQ chips, ARM exception entry, and an MFD syscon phandle named `syscon`.

## Integration Points
It binds `cnxt,cx92755-ic`. The syscon integration is required to route the interrupt controller output as regular IRQs rather than another channel.

## Risks
Failure after register mapping does not unmap the controller. The handler loops indefinitely until both status registers are empty, so stuck level lines will keep dispatching. It always prioritizes low bank over high bank.

## Test/Build Signals
Runtime signals include successful syscon lookup, no domain/generic-chip allocation errors, interrupt enables initially zero, channel control written to 1, and correct ack writes to low/high clear registers.
