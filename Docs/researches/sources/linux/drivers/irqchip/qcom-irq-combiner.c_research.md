# Research: sources/linux/drivers/irqchip/qcom-irq-combiner.c

## Purpose
This file implements the Qualcomm ACPI interrupt combiner (`QCOM80B1`). It exposes multiple read-only status registers as child interrupts behind one parent summary IRQ.

## Important APIs/Data Structures
`struct combiner_reg` stores a mapped status register and software-enabled bitmask. `struct combiner` stores the child domain, parent IRQ, total IRQ count, register count, and flexible array of registers. The local `irq_chip` only updates software enable masks because hardware status registers are read-only.

## Control Flow
Probe counts ACPI Generic Register resources, allocates the combiner, maps each register resource, totals the bit widths into `nirqs`, obtains the parent IRQ, creates a linear domain, and chains the parent handler. The handler reads each status register, ANDs with the software enabled mask, warns if disabled bits triggered the parent, and dispatches set child bits through the domain.

## Dependencies
The driver depends on ACPI resource walking, platform IRQ discovery, devm MMIO mapping, irqdomain, chained IRQ handling, and ACPI HID `QCOM80B1`.

## Integration Points
It is registered as a builtin platform driver with an ACPI match table. Child interrupts are translated only for ACPI fwspecs with hwirq and resource flags; edge flags are rejected.

## Risks
There is no hardware mask/ack, so disabled interrupt noise is only filtered in software. Register resource validation rejects non-memory space, nonzero bit offset, and widths greater than 32. Parent IRQ absence defers probe.

## Test/Build Signals
Build signal is `builtin_platform_driver(qcom_irq_combiner_driver)`. Runtime validation includes ACPI CRS parsing, software mask/unmask filtering, warning path for unexpected disabled IRQs, and level child dispatch.
