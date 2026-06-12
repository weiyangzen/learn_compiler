# Research: sources/linux/drivers/gpio/gpio-sodaville.c

## Purpose
`gpio-sodaville.c` provides GPIO and interrupt support for Intel Sodaville SoC public GPIOs exposed as a PCI function. It supports 12 GPIOs and level-high/level-low interrupts.

## Important APIs/data structures
`struct sdv_gpio_chip_data` stores the legacy IRQ base, mapped GPIO BAR, IRQ domain, generic IRQ chip, and `gpio_generic_chip`. Register constants cover output, output enable, input, status, type, interrupt mask, and mux control. IRQ support uses a generic IRQ chip and a legacy IRQ domain.

## Control flow
PCI probe enables the device, maps BAR0, optionally writes `intel,muxctl`, initializes a generic GPIO chip for input/output/direction, registers the gpiochip, then sets up IRQ support. IRQ setup allocates descriptors, masks and acknowledges all interrupt sources, requests the PCI IRQ shared handler, allocates a generic IRQ chip, configures mask/eoi/type registers, and creates a legacy IRQ domain. The shared parent IRQ handler reads latched status, intersects it with the interrupt mask, and dispatches pending lines through the IRQ domain. IRQ type supports only level-high and level-low by updating bit fields in GPIT1R0/GPIT1R1.

## Dependencies
The driver depends on PCI core helpers, managed PCI BAR mapping, generic GPIO helpers, generic IRQ chips, irqdomain legacy mapping, OF property access for mux control, and shared IRQ handling.

## Integration points
The driver binds to Intel vendor ID and device ID `0x2e67` and is registered as a built-in PCI driver with suppressed bind attributes. It exposes 12 dynamic GPIOs and a legacy IRQ domain for interrupt consumers.

## Risks
Interrupt support is registered after the gpiochip; a failure there aborts probe but relies on devm cleanup for already registered resources. Only level interrupts are accepted. The hardware latches level IRQs, so the code uses fasteoi semantics and comments warn about ACK/unmask ordering. Optional mux-control writes can change pin routing based on firmware data.

## Test/build signals
Build coverage requires PCI, generic GPIO, and IRQ domain support. Runtime checks include PCI probe and BAR mapping, optional `intel,muxctl` write, 12-line GPIO direction/get/set, IRQ descriptor allocation, shared PCI IRQ handler, level-high/low interrupt delivery, rejection of edge trigger types, and correct EOI/mask behavior.
