# Research: sources/linux/drivers/gpio/gpio-ep93xx.c

## Purpose
Cirrus EP93xx GPIO driver using generic MMIO GPIO callbacks with optional interrupt support for A/B and F-style GPIO interrupt blocks.

## Important APIs and Data Structures
`struct ep93xx_gpio_chip` embeds a `gpio_generic_chip` and optional `ep93xx_gpio_irq_chip`. The IRQ chip stores base address and cached interrupt enable, mask, type, and debounce bytes. Register offsets define the interrupt controller layout.

## Control Flow
Probe maps named `data` and `dir` resources, initializes a byte-wide generic chip, and if IRQs are present calls `ep93xx_setup_irqs()`. A/B interrupt chips use one shared requested IRQ that scans status bits. F-style chips use multiple parent IRQs and a chained handler that maps parent index to GPIO offset. IRQ type setup forces the line to input, updates cached type bits, chooses edge or level handler, and writes hardware. Both-edge triggers are emulated by toggling polarity on ack.

## Dependencies
Depends on named platform resources, GPIO generic, IRQ/gpiochip IRQ support, platform IRQ count, and optional debounce pinconf.

## Integration Points
OF compatible is `cirrus,ep9301-gpio`. Driver registration uses `postcore_initcall`. IRQ support is conditional on platform IRQ resources.

## Risks
The code logs setup IRQ errors but continues to register the gpiochip. Cached interrupt state must remain synchronized with hardware. Both-edge emulation depends on ack ordering. There is a TODO to replace `handle_simple_irq()` when fully hierarchical.

## Test and Build Signals
Build requires GPIO generic and IRQ support. Runtime tests should cover no-IRQ GPIO-only instances, one-parent A/B IRQ mode, multi-parent F IRQ mode, debounce config, both-edge toggling, and named resource availability.
