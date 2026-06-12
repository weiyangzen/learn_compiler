# Research: sources/linux/drivers/gpio/gpio-aspeed.c

## Purpose
This driver supports parallel GPIO controllers on Aspeed AST2400, AST2500, AST2600, and AST2700 SoCs. It provides GPIO direction/value control, IRQ support, reset tolerance, debounce, and optional coprocessor ownership handling.

## Important APIs/Data Structures
- `struct aspeed_gpio_config` describes generation-specific GPIO count, bank properties, low-level operations, debounce timers, and data-cache requirements.
- `struct aspeed_gpio` holds the `gpio_chip`, MMIO base, clock, lock, IRQ, debounce allocation state, output cache, and config.
- `struct aspeed_gpio_llops` abstracts G4-style banked registers and G7 per-line control registers.
- `aspeed_gpio_irq_chip` implements IRQ ack, mask, unmask, type, and debug printing.

## Control Flow
`aspeed_gpio_probe()` maps MMIO, initializes locking, gets match data and optional debounce clock, determines `ngpios`, initializes callbacks, optionally builds an output data cache, initializes privilege control, configures the parent IRQ through `gpio_irq_chip`, allocates debounce timer state, and registers the chip. GPIO and IRQ callbacks validate bank capabilities, update registers through llops, and serialize register changes.

## Dependencies
The file depends on platform OF matching, clocks, gpiolib, pinctrl consumer APIs, IRQ integration, MMIO, raw spinlocks, hash tables for debounce allocation, and Aspeed-specific GPIO/coprocessor interfaces.

## Integration Points
It is selected by `CONFIG_GPIO_ASPEED`, binds to four Aspeed compatible strings, and exposes SoC GPIOs to gpiolib and interrupt consumers.

## Risks
Different SoC generations have different register layouts and line capabilities, so config data must match hardware. Debounce requires a valid clock and scarce timer allocation. Coprocessor ownership and command-source changes can race if request/free paths are wrong.

## Test/Build Signals
Build coverage checks Aspeed headers, clock APIs, and IRQ chip wiring. Runtime success includes MMIO mapping, optional clock acquisition, parent IRQ setup, GPIO registration, and working debounce/reset-tolerance `set_config()` paths.
