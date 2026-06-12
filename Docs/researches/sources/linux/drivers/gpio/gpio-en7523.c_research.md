# Research: sources/linux/drivers/gpio/gpio-en7523.c

## Purpose
Airoha EN7523 GPIO driver exposing 32 MMIO GPIOs through generic GPIO helpers plus custom direction/output-enable handling.

## Important APIs and Data Structures
`struct airoha_gpio_ctrl` embeds `gpio_generic_chip` and stores data, two direction registers, and output-enable register bases. Direction bits are stored as one bit every two bits in the lower or upper direction register.

## Control Flow
Probe maps four resources: data, low direction, high direction, and output enable. It initializes a generic chip with the data register, sets 32 GPIOs, and overrides direction and get-direction callbacks. Direction-output sets the relevant direction bit, writes the value through `gpio_generic_chip_set()`, then enables output. Direction-input clears direction and output-enable bits.

## Dependencies
Depends on platform MMIO resources, OF match data, generic GPIO support, and direct `ioread32()`/`iowrite32()` access.

## Integration Points
OF compatible is `airoha,en7523-gpio`. Value get/set come from the generic chip, while direction is local to this driver.

## Risks
No explicit locking protects read-modify-write operations on direction and output registers, so concurrent GPIO operations could race. Direction bit layout uses `(gpio % 16) * 2`; incorrect hardware assumptions would misconfigure lines. There is no IRQ support.

## Test and Build Signals
Build requires GPIO generic and platform OF support. Runtime tests should exercise lower and upper 16-line direction registers, output-enable state, value write before output enable, and gpiochip registration for 32 lines.
