# Research: sources/linux/drivers/irqchip/irq-mvebu-pic.c

## Purpose
This module supports the Marvell Armada 7K/8K PIC, a per-CPU cascaded interrupt controller with 32 local interrupt sources behind a percpu parent IRQ.

## Important APIs/Data Structures
`struct mvebu_pic` holds MMIO base, parent IRQ, domain, and platform device. `mvebu_pic_chip` implements local mask, unmask, EOI, and chip-name printing. The domain maps hwirqs to percpu devid IRQs using `handle_percpu_devid_irq`.

## Control Flow
`mvebu_pic_probe()` allocates state, maps registers, parses the parent IRQ, creates a 32-entry linear domain, installs the cascade handler and handler data, and enables the parent IRQ on each CPU. Reset masks all interrupts and clears causes. The cascade handler reads `PIC_CAUSE` and forwards each set bit into the domain. Remove disables the percpu parent IRQ on each CPU and removes the domain.

## Dependencies
It depends on OF platform probing, chained IRQ helpers, percpu IRQ APIs, irqdomains, MMIO accessors, and Linux module platform-driver infrastructure.

## Integration Points
The platform driver matches `"marvell,armada-8k-pic"`. Consumers use one-cell interrupt specs resolved by `irq_domain_xlate_onecell`.

## Risks
Mask semantics are inverted compared with many controllers: reset writes zero to `PIC_MASK`, mask sets bits, and unmask clears bits. The cascade handler dispatches all cause bits without intersecting mask bits, relying on hardware cause behavior. Parent IRQ must be percpu-capable.

## Test/Build Signals
Signals include per-CPU parent enable/disable, cause-bit EOI writes, one-cell mapping, and cascade dispatch on each CPU without spurious domain errors.
