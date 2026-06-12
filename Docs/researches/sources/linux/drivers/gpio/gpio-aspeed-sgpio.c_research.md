# Research: sources/linux/drivers/gpio/gpio-aspeed-sgpio.c

## Purpose
This driver supports Aspeed serial GPIO controllers, including older AST2400/AST2500 SGPIO and newer AST2600/AST2700 SGPIOM layouts. It exposes paired input/output serial GPIO lines and optional interrupt support.

## Important APIs/Data Structures
- `struct aspeed_sgpio_pdata` carries generation-specific pin masks, configuration register offsets, and low-level operations.
- `struct aspeed_sgpio` stores the `gpio_chip`, MMIO base, clock, raw spinlock, and match data.
- `struct aspeed_sgpio_llops` abstracts G4 versus G7 register layout differences.
- `aspeed_sgpio_irq_chip` implements GPIO IRQ mask, unmask, ack, and type configuration.

## Control Flow
`aspeed_sgpio_probe()` maps MMIO, obtains match data, reads `ngpios` and `bus-frequency`, computes the serial clock divider from the APB clock, enables the SGPIO engine, initializes GPIO callbacks and valid masks, configures IRQ integration, and registers the chip. GPIO callbacks distinguish input and output offsets and call generation-specific register operations under a raw spinlock.

## Dependencies
The driver depends on platform resources, OF/device properties, clock APIs, MMIO accessors, gpiolib, IRQ chip integration, and raw spinlocks.

## Integration Points
It is built by `CONFIG_GPIO_ASPEED_SGPIO` and binds to `aspeed,ast2400-sgpio`, `aspeed,ast2500-sgpio`, `aspeed,ast2600-sgpiom`, and `aspeed,ast2700-sgpiom`.

## Risks
Line numbering doubles the configured serial GPIO count to represent input/output halves, so valid-mask logic is critical. Divider computation can reject unsupported bus frequencies. G4/G7 register abstractions must stay aligned with SoC-specific layouts.

## Test/Build Signals
Build coverage checks clock, IRQ, and MMIO APIs. Runtime signals include valid `ngpios` multiple of 8, valid `bus-frequency`, successful clock lookup, enabled SGPIO config register, and GPIO/IRQ registration.
