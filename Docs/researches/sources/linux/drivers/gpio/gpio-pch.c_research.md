# Research: sources/linux/drivers/gpio/gpio-pch.c

## Purpose
This PCI GPIO driver supports Intel EG20T and ROHM/LAPIS ML7223 IOH GPIO blocks, exposing 8 or 12 MMIO GPIO lines with interrupt support and suspend/resume register preservation.

## Important APIs/Data Structures
`struct pch_regs` describes the MMIO register block. `struct pch_gpio` stores mapped base, register pointer, device, gpiochip, saved register state, allocated IRQ base, IOH variant, and spinlock. Variant line counts come from `gpio_pins[]`.

## Control Flow
Probe enables PCI, maps BAR 1, initializes the gpiochip, registers it, allocates Linux IRQ descriptors, masks/enables hardware interrupts, requests the shared PCI IRQ, and creates an irq generic chip. GPIO set/direction operations update `po` and `pm` under spinlock. The parent IRQ handler reads `istatus`, masks to valid pins, and calls `generic_handle_irq()` for each line.

## Dependencies
The driver depends on PCI managed resource APIs, MMIO accessors, generic IRQ chip helpers, GPIO core, and simple PM ops.

## Integration Points
The `to_irq` callback maps GPIO offsets to `chip->irq_base + offset`. IRQ type programming writes mode fields into `im0` or `im1`, using different fields for edge/level trigger types. ML7223n additionally saves/restores `gpio_use_sel`.

## Risks
If IRQ descriptor allocation fails, probe still registers GPIOs but `to_irq` returns invalid values because `irq_base` is set to -1. IRQ type default returns 0 for unsupported types instead of an error, which may hide invalid configurations. Direction registers are masked to variant line count, so incorrect variant data would corrupt GPIO mode.

## Test/Build Signals
Build requires PCI, GPIO, and IRQ generic chip support. Runtime validation should cover each PCI ID, GPIO direction/value, interrupt type programming across im0/im1, suspend/resume register restore, and the no-IRQ-descriptor fallback path.
