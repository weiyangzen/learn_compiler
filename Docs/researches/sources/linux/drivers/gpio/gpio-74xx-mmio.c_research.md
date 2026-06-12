# Research: sources/linux/drivers/gpio/gpio-74xx-mmio.c

## Purpose
This platform driver exposes simple memory-mapped 74xx logic devices as fixed-direction GPIO controllers. It uses generic MMIO GPIO support for devices that are either input buffers or output latches.

## Important APIs/Data Structures
- OF match data encodes line count and direction flags using `MMIO_74XX_DIR_IN`, `MMIO_74XX_DIR_OUT`, and `MMIO_74XX_BIT_CNT()`.
- `struct mmio_74xx_gpio_priv` stores the decoded flags and generic GPIO wrapper.
- GPIO callbacks implement direction queries and reject unsupported direction changes.

## Control Flow
`mmio_74xx_gpio_probe()` obtains match data, maps the first platform resource as the data register, initializes a generic GPIO chip with either data-in or data-out accessors, installs direction callbacks, and registers the GPIO chip.

## Dependencies
The driver depends on platform devices, OF matching, gpiolib generic MMIO helpers, and a single MMIO resource supplied by firmware.

## Integration Points
It is built by `CONFIG_GPIO_74XX_MMIO`. Compatible strings cover multiple TI 74xx buffer, latch, and flip-flop parts, making the OF match table the main hardware integration contract.

## Risks
The direction is fixed by match data, not hardware discovery. Incorrect compatible strings can expose an output latch as an input buffer or vice versa. The generic MMIO configuration assumes one compact data register and simple bit ordering.

## Test/Build Signals
Compile coverage requires `CONFIG_GPIO_74XX_MMIO` and generic GPIO support. Runtime signals include successful resource mapping and a GPIO chip with the line count implied by the compatible string.
