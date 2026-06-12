# Research: sources/linux/drivers/gpio/gpio-lpc32xx.c

## Purpose
This driver supports NXP LPC32xx GPIO, GPI, and GPO banks. It registers six gpiochips for P0, P1, P2, GPIO P3, input-only GPI P3, and output-only GPO P3 using fixed legacy base ranges and bank-specific register mappings.

## Important APIs/Data Structures
`struct gpio_regs` describes per-bank register offsets, and `struct lpc32xx_gpio_chip` combines a gpiochip, register map, and shared base pointer. Static name arrays label each bank. Helper functions handle P0/P1/P2 contiguous bit mappings, special GPIO P3 input/output bit mappings, GPI P3 input bits, and GPO P3 output bits.

## Control Flow
Probe maps the shared MMIO resource, iterates the static `lpc32xx_gpiochip` array, assigns parent and OF xlate fields, stores the base pointer, and registers each gpiochip. GPIO callbacks directly write set/clear/direction registers or read state registers based on bank type.

## Dependencies
It depends on platform MMIO, OF matching and phandle translation, raw MMIO access, static gpiochip registration, and gpiolib.

## Integration Points
The OF compatible is `nxp,lpc3220-gpio`. `lpc32xx_of_xlate` expects three-cell GPIO specifiers where the first argument selects the bank and the second selects the pin.

## Risks
The driver ignores return values from `devm_gpiochip_add_data`, so partial registration failures are not propagated. It uses static global gpiochip objects, which assumes a single controller instance. Several `to_irq` callbacks intentionally return `-ENXIO`, documenting absent IRQ mapping.

## Test/Build Signals
Build signals are platform driver and OF table registration. Runtime tests should cover all six gpiochips, fixed base numbering, P3 special bit mappings, input-only/output-only bank behavior, OF xlate bank validation, and handling of invalid pins.
