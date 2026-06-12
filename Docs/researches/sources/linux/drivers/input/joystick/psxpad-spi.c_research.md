# Research: sources/linux/drivers/input/joystick/psxpad-spi.c

## Purpose
This SPI driver supports PlayStation 1/2 joypads connected through an SPI interface. It polls the controller at about 60 Hz, decodes digital and analog pad modes, and optionally exposes rumble force feedback.

## Important APIs/data structures
`struct psxpad` stores the SPI device, input device, physical path, motor state, command buffer, and response buffer. Static command arrays implement poll, configuration entry/exit, and motor enable sequences. `REVERSE_BIT()` handles LSBFIRST protocol encoding/decoding.

## Control flow
`psxpad_spi_probe()` allocates managed state/input, configures axes/buttons, optionally initializes memless FF, sets SPI mode 3 and 125 kHz speed, sets input polling callbacks and intervals, registers input, and enables runtime PM. `psxpad_spi_poll()` enables motors, sends the poll command with motor bytes, checks response type, decodes button bits and analog axes, and syncs. Open/close update runtime PM usage.

## Dependencies
The driver depends on SPI, input polling, runtime PM, and optional `CONFIG_JOYSTICK_PSXPAD_SPI_FF` for rumble support through the memless FF API.

## Integration points
It registers an SPI driver named `psxpad-spi` with matching SPI ID. The input device uses `BUS_SPI` and a physical path derived from the SPI device name. Users can tune polling through input poll intervals defined by the driver.

## Risks
The probe writes `spi->controller->min_speed_hz` and `max_speed_hz`, which changes controller-wide speed bounds rather than only this device. Poll calls `psxpad_control_motor()` every cycle, so with FF enabled it repeatedly sends configuration commands before polling. `spi_set_drvdata()` is not visible, yet suspend uses `spi_get_drvdata()`, so suspend may not retrieve `pad`.

## Test/build signals
Build with SPI/input and optionally PSXPAD SPI FF. Runtime tests should verify digital and analog response IDs, axis bit reversal, runtime PM open/close, rumble effect updates, suspend motor clearing, and SPI speed/mode setup on the target controller.
