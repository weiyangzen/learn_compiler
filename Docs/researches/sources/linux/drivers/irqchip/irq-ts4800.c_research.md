# Research: sources/linux/drivers/irqchip/irq-ts4800.c

## Purpose
This file implements the multiplexed IRQ controller in the TS-4800 FPGA. It exposes eight child interrupts behind one parent IRQ and provides simple mask/unmask behavior.

## Important APIs/Data Structures
`struct ts4800_irq_data` stores the MMIO base, platform device, and child domain. `ts4800_chip` supplies mask, unmask, and chip-name printing callbacks. `ts4800_ic_ops` maps one-cell hwirqs to `handle_simple_irq`.

## Control Flow
`ts4800_ic_probe()` allocates state, maps registers, masks all IRQs, maps the parent IRQ, creates an eight-entry linear domain, chains the parent handler, and stores driver data. The chained handler reads `IRQ_STATUS`, reports bad IRQ if none are pending, then dispatches each set bit through the child domain.

## Dependencies
The driver depends on platform device probing, OF IRQ/address helpers, chained IRQ handling, irqdomain, and 16-bit MMIO accessors.

## Integration Points
Compatible string is `technologic,ts4800-irqc`. The child domain uses one-cell interrupt specifiers and is removed during platform remove.

## Risks
There is no ack callback; interrupt clearing must be handled by the FPGA/status side or child devices. Mask register updates are read-modify-write without an explicit lock, relying on limited concurrency. Status zero on parent IRQ is treated as bad IRQ.

## Test/Build Signals
Build signal is `module_platform_driver`. Runtime validation includes all eight status bits, mask/unmask register updates, parent chained delivery, and domain removal.
