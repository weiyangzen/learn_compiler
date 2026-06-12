# Research: sources/linux/include/linux/spi/spi_gpio.h

## Purpose
This header defines platform data for the GPIO-backed bitbanged SPI host controller.

## Important APIs/data structures
`struct spi_gpio_platform_data` contains `num_chipselect`, the number of target devices supported by the bitbanged bus.

## Control flow
Legacy platform code creates a `spi_gpio` platform device with this platform data. The controller driver registers an SPI bus with the requested chip-select capacity.

## Dependencies
It has no direct includes and uses kernel integer types from consumers.

## Integration points
The header links platform-device board descriptions, GPIO bitbanging, and ordinary `spi_board_info` device registration.

## Risks
If a board later switches to a native controller, stale `spi_gpio` platform devices and controller data should be removed. Wrong chip-select counts prevent device registration or expose nonexistent selects.

## Test/build signals
Build signals are board and `spi_gpio` driver compilation. Runtime signals include registered bitbanged SPI bus and working target selection.
