# Research: sources/linux/drivers/gpio/gpio-idt3243x.c

## Purpose
This driver supports the GPIO/PIC block on IDT/Renesas 79RC3243x systems. It exposes GPIOs through the generic MMIO helper and optionally attaches interrupt-controller behavior when firmware requests it.

## Important APIs/Data Structures
`struct idt_gpio_ctrl` stores a `gpio_generic_chip`, PIC base, GPIO base, and interrupt mask cache. Register definitions cover PIC pending/mask and GPIO direction/data/interrupt-level/status. Key functions include `idt_gpio_dispatch`, IRQ type/ack/mask/unmask callbacks, `idt_gpio_irq_init_hw`, and `idt_gpio_probe`.

## Control Flow
Probe maps the `"gpio"` resource, initializes a generic GPIO chip using the data and direction registers, optionally overrides `ngpios`, and, if `interrupt-controller` is present, maps the `"pic"` resource, gets the parent IRQ, configures the gpio IRQ chip, and registers the gpiochip. Interrupt dispatch reads PIC pending bits, masks out cached disabled lines, and forwards each mapped child IRQ.

## Dependencies
It depends on platform resources named `gpio` and optionally `pic`, property APIs, generic GPIO helpers, and chained IRQ handling.

## Integration Points
The OF compatible is `idt,32434-gpio`. Gpiolib handles ordinary GPIO operations through `gpio_generic_chip_init`, while this driver provides the controller-specific PIC masking and level-only interrupt configuration.

## Risks
Hardware supports only level-triggered GPIO IRQs; edge requests return `-EINVAL`. `idt_gpio_ack` writes `~BIT(hwirq)` to the status register, so correctness depends on the hardware's clear semantics. Missing `"pic"` resources or parent IRQs fail probe only when interrupt-controller mode is requested.

## Test/Build Signals
Build signals are the platform driver and OF table. Runtime validation should cover GPIO-only mode, interrupt-controller mode, level-high/level-low type programming, mask-cache synchronization to the PIC mask register, and `ngpios` property handling.
