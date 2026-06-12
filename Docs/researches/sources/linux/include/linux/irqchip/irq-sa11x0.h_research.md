# Research: sources/linux/include/linux/irqchip/irq-sa11x0.h

## Purpose
This header declares non-Device-Tree initialization for the SA11x0 interrupt controller.

## Important APIs and Data Structures
The only API is `sa11x0_init_irq_nodt(int irq_start, resource_size_t io_start)`, marked `__init`.

## Control Flow
Legacy platform setup calls this function with a Linux IRQ base and controller I/O start address to initialize SA11x0 IRQ handling before devices request interrupts.

## Dependencies
It depends on init annotations and `resource_size_t` from the broader kernel include context.

## Integration Points
It integrates old SA11x0 ARM platform code with generic IRQ handling without relying on firmware description.

## Risks
Wrong IRQ base or I/O start values mis-map every controller interrupt. Because this is non-DT setup, platform data must be accurate.

## Test/Build Signals
Builds should include SA11x0 legacy platform support. Runtime tests should verify boot-time IRQ initialization and interrupt delivery from SA11x0 devices.
