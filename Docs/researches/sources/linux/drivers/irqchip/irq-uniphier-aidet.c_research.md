# Research: sources/linux/drivers/irqchip/irq-uniphier-aidet.c

## Purpose
This file implements Socionext UniPhier AIDET, an interrupt detector/inverter placed in front of a parent interrupt controller. It lets active-low or falling-edge inputs be converted into parent-supported high/rising triggers.

## Important APIs/Data Structures
`struct uniphier_aidet_priv` stores the hierarchical domain, MMIO base, spinlock, and saved inverter register values. `uniphier_aidet_irq_chip` forwards mask/unmask/eoi/affinity to the parent and implements local type conversion. The domain supports 256 hwirqs.

## Control Flow
Probe locates the parent domain, maps registers, initializes the lock, creates a hierarchical domain, and stores private data. Allocation validates one IRQ, translates hwirq/type, normalizes low/falling types to high/rising for the parent, installs the AIDET irqchip, and allocates a GIC-style parent SPI. Type changes update the detector configuration bit for the hwirq and forward the normalized type to the parent.

## Dependencies
The driver depends on platform probing, OF parent discovery, hierarchical irqdomain, parent GIC-style fwspecs, MMIO, spinlocks, and PM noirq hooks.

## Integration Points
Compatible strings cover multiple UniPhier SoCs from LD4 through NX1. The driver creates a 256-line child domain and forwards all valid child interrupts to the parent domain using the same hwirq number.

## Risks
Only one IRQ can be allocated per call. Parent fwspec construction assumes a GIC-style parent. Inverter configuration must be saved/restored across suspend, or low/falling interrupts will be misinterpreted after resume.

## Test/Build Signals
Build signal is `builtin_platform_driver`. Runtime validation should cover low/high level and falling/rising edge conversion, suspend/resume save/restore, and allocation rejection for hwirqs >= 256.
