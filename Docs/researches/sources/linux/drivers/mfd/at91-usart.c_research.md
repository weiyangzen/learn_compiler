# Research: sources/linux/drivers/mfd/at91-usart.c

## Purpose
Selects whether an AT91 USART hardware block is exposed to the serial driver or the SPI-mode driver. It is a small MFD mode dispatcher driven by the `atmel,usart-mode` firmware property.

## Important APIs/Data Structures
- `at91_usart_spi_subdev` names the `at91_usart_spi` child.
- `at91_usart_serial_subdev` names the `atmel_usart_serial` child.
- `at91_usart_mode_probe()` reads `atmel,usart-mode`, validates it against DT binding constants, and registers one child.

## Control Flow
Probe defaults to serial mode, reads the optional firmware property, selects the matching child cell for SPI or serial mode, rejects unknown values, and registers exactly one child with `devm_mfd_add_devices()`.

## Dependencies
Depends on platform driver matching for AT91 USART compatibles, DT binding constants from `dt-bindings/mfd/at91-usart.h`, device properties, and MFD core.

## Integration Points
The selected child takes over the hardware block for either serial or SPI operation. The parent itself does not map registers or manage clocks; those responsibilities are left to the child driver selected by mode.

## Risks
An invalid `atmel,usart-mode` prevents any child from binding. The default serial behavior matters for old device trees lacking the property. Only one function can be exposed, so firmware must not expect simultaneous SPI and UART children.

## Test/Build Signals
Build with AT91 USART MFD plus serial/SPI children. Runtime tests should instantiate nodes with absent, serial, SPI, and invalid `atmel,usart-mode` values and confirm the expected single child appears.
