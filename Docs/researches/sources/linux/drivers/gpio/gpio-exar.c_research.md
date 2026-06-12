# Research: sources/linux/drivers/gpio/gpio-exar.c

## Purpose
GPIO driver for Exar XR17V35X UART chips, exposing MPIO pins from a PCI UART device through a child platform device.

## Important APIs and Data Structures
`struct exar_gpio_chip` stores gpiochip, regmap, IDA index, label, first pin, and optional cascaded register offset. Helper functions translate GPIO offsets into MPIO select/value register addresses and bit positions.

## Control Flow
Probe gets the parent PCI device and uses BAR0 already mapped by the UART driver. It reads `exar,first-pin` and `ngpios`, doubles `ngpios` and computes `cascaded_offset` for cascaded devices, initializes an MMIO regmap, allocates a unique IDA index, fills gpiochip callbacks, and registers the chip. Direction-output writes the level first and then clears the select bit to output. Direction-input sets the select bit.

## Dependencies
Depends on parent PCI UART mapping, platform properties, regmap MMIO, IDA allocation, and GPIO core.

## Integration Points
Platform driver name is `gpio_exar`. It expects a parent PCI device and properties supplied by the UART-side integration code.

## Risks
The driver assumes `pcim_iomap_table(pcidev)[0]` is already valid. Cascaded detection is derived from PCI device ID bit fields. Comments state regmap operation return values are generally not checked for basic accessors. `sprintf()` is safe only because the label buffer and index range are small, but no bound is used.

## Test and Build Signals
Build requires PCI, regmap, platform device, and GPIO support. Runtime validation should cover primary and cascaded devices, first-pin offsets, direction register semantics, forced value writes, and IDA cleanup.
