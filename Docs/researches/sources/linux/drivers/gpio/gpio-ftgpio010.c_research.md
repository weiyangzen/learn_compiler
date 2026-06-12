# Research: sources/linux/drivers/gpio/gpio-ftgpio010.c

## Purpose
Faraday FTGPIO010/Gemini/Moxart GPIO driver with generic MMIO GPIO operations, interrupt support, and optional debounce using the silicon clock.

## Important APIs and Data Structures
`struct ftgpio_gpio` stores device, `gpio_generic_chip`, MMIO base, and optional clock. Register definitions include data, direction, interrupt enable/status/type, both-edge, level, and debounce registers. `ftgpio_irq_chip` provides ack, mask, unmask, and set-type callbacks.

## Control Flow
Probe maps MMIO, gets a parent IRQ, optionally enables a clock, initializes a generic chip with input, set, clear, and direction registers, configures optional debounce callback, initializes gpio irqchip parent data, disables and clears interrupts, clears debounce, and registers the chip. IRQ handler reads raw interrupt status and dispatches child IRQs. Type setup programs edge/level/polarity/both-edge registers and sets the Linux IRQ handler accordingly.

## Dependencies
Depends on platform MMIO/IRQ resources, optional clock, GPIO generic, gpiochip IRQ integration, and OF compatibles.

## Integration Points
Compatibles are `cortina,gemini-gpio`, `moxa,moxart-gpio`, and `faraday,ftgpio010`. The driver is registered built-in via `builtin_platform_driver()`.

## Risks
Debounce uses a single shared prescaler; if another line already enabled debounce with a different divisor, new requests fail. Debounce calculation uses `clk_get_rate()` and the requested microsecond argument directly as divisor target. IRQ raw status is used for demux. There is no explicit locking around interrupt register programming.

## Test and Build Signals
Build requires GPIO generic, IRQ, and clock APIs. Runtime tests should cover trigger modes, interrupt clearing, debounce first-user and conflicting-user cases, optional clock deferral, and all compatible strings.
