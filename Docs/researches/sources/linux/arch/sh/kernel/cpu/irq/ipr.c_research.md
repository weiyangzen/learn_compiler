# Research: sources/linux/arch/sh/kernel/cpu/irq/ipr.c

## Purpose
Registers SH interrupt sources that are controlled through interrupt-priority registers and wires them into the generic IRQ subsystem.

## Important APIs/Data Structures
- Function `disable_ipr_irq()`.
- Function `enable_ipr_irq()`.
- Function `register_ipr_controller()`.
- Export `EXPORT_SYMBOL(register_ipr_controller);`.
- Key local object `struct irq_chip *chip = irq_data_get_irq_chip(data);`.
- Key local object `struct ipr_data *p = irq_data_get_irq_chip_data(data);`.
- Key local object `struct ipr_data *p = irq_data_get_irq_chip_data(data);`.

## Control Flow
Registration installs mask/unmask callbacks, allocates descriptors for each listed IRQ, binds `handle_level_irq`, attaches per-IRQ metadata, and writes the hardware priority field to zero until the line is explicitly enabled.

## Dependencies
- Includes <linux/init.h>
- Includes <linux/interrupt.h>
- Includes <linux/io.h>
- Includes <linux/irq.h>
- Includes <linux/kernel.h>
- Includes <linux/module.h>
- Includes <linux/topology.h>
- Exports symbols to other SH architecture objects or drivers.

## Integration Points
- Publishes `EXPORT_SYMBOL(register_ipr_controller);` to other translation units.

## Risks
Interrupt-priority writes are direct hardware manipulation. Wrong shift values or offsets disable the wrong IRQ source or cause hard-to-debug interrupt storms.

## Test/Build Signals
- Build signal is successful compilation and linkage into the selected SH kernel configuration.
- Consumers linking against the exported symbol are an additional build-time guardrail.
