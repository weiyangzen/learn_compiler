# Research: sources/linux/include/linux/gpio-pxa.h

## Purpose
This header declares PXA platform GPIO helpers and platform data. It supports legacy PXA GPIO numbering, bank calculation, IRQ-to-GPIO conversion, and wake configuration hooks.

## Important APIs/Data Structures
Macros `GPIO_bit(x)` and `gpio_to_bank(gpio)` compute a per-bank bit and bank number. The global `pxa_last_gpio` records the highest valid platform GPIO. `pxa_irq_to_gpio()` converts IRQ numbers to GPIO numbers. `struct pxa_gpio_platform_data` carries an IRQ base and optional `gpio_set_wake()` callback.

## Control Flow
PXA GPIO users calculate bank and bit positions from a global GPIO number, query `pxa_last_gpio` for platform limits, and call `pxa_irq_to_gpio()` when mapping interrupt lines back to GPIOs. Platform data supplies the IRQ base and wake-control callback to the GPIO driver.

## Dependencies
This header has no explicit include dependencies; it relies on basic C types being available where the platform data is used.

## Integration Points
PXA board files or platform drivers pass `pxa_gpio_platform_data` to the PXA GPIO controller. IRQ and wake code use the conversion and callback declarations.

## Risks
The comment notes holes in the GPIO number space for SoCs with fewer on-chip GPIOs, so callers must not assume dense numbering up to bank boundaries. `GPIO_bit()` uses 32-bit shifts and expects a valid bit number modulo 32.

## Test/Build Signals
Build signals include successful linkage to the PXA GPIO implementation. Runtime signals include correct bank/bit calculations, valid IRQ-to-GPIO conversion, wake callback behavior, and handling of SoCs with non-dense GPIO ranges.
