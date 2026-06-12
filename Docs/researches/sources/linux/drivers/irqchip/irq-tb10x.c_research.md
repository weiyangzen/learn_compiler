# Research: sources/linux/drivers/irqchip/irq-tb10x.c

## Purpose
This file implements the Abilis TB10x interrupt controller as a 32-line generic-chip irqdomain with one or more chained parent interrupts.

## Important APIs/Data Structures
The driver uses generic irqchip structures rather than a custom state object. Register offsets cover enable, status, source mode/polarity, interrupt mode/polarity, and force. `tb10x_irq_set_type()` updates source mode and polarity registers and switches between level and edge chip types.

## Control Flow
`of_tb10x_init_irq()` requests and maps the MMIO resource, creates a 32-entry domain, allocates two generic chip types, configures level and edge callbacks/registers, chains all parent IRQs listed in the node, then initializes hardware registers to disabled, level/polarity defaults, and cleared pending state. The cascade handler dispatches the parent IRQ number into the domain.

## Dependencies
The driver depends on OF resource parsing, manual mem-region management, generic irqchip helpers, irqdomain linear mapping, and chained IRQ setup.

## Integration Points
Compatible string is `abilis,tb10x-ictl`. The child domain accepts standard generic-chip translations; all parent interrupts declared on the node use the same cascade path.

## Risks
The cascade handler passes the Linux parent IRQ number to `generic_handle_domain_irq()`, so firmware/hwirq mapping assumptions are important. Trigger programming uses bitwise toggles from default set values; incorrect defaults would invert mode/polarity. Error paths manually release mappings and memory regions.

## Test/Build Signals
Build signal is `IRQCHIP_DECLARE`. Runtime validation should include all four trigger types, multiple parent interrupts, pending clear on edge IRQs, and no resource leaks on init failures.
