# Research: sources/linux/include/linux/irqchip/arm-vic.h

## Purpose
This header declares initialization for the older ARM VIC interrupt controller.

## Important APIs and Data Structures
The only API is `vic_init(void __iomem *base, unsigned int irq_start, u32 vic_sources, u32 resume_sources)`.

## Control Flow
Platform code calls `vic_init()` with the MMIO base, Linux IRQ base, available source bitmask, and resume-source bitmask to set up the controller.

## Dependencies
It depends on MMIO pointer annotations and fixed-width integer types.

## Integration Points
It integrates legacy ARM platforms with the generic IRQ subsystem through the VIC driver implementation.

## Risks
Incorrect source masks or IRQ base assignment can misroute legacy interrupts or break wake/resume behavior.

## Test/Build Signals
Tests should cover boot-time interrupt delivery on VIC platforms and suspend/resume behavior for configured resume sources.
