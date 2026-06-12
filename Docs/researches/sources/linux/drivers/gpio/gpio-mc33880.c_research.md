# Research: sources/linux/drivers/gpio/gpio-mc33880.c

## Purpose
This SPI driver exposes the Freescale MC33880 high-side/low-side switch as an 8-line output-only GPIO expander. It writes a cached output byte to the switch over SPI.

## Important APIs/Data Structures
`struct mc33880` stores a mutex, cached `port_config` byte, `struct gpio_chip`, and `struct spi_device`. `mc33880_write_config()` sends the cached byte through `spi_write()`. `mc33880_set()` locks and delegates to `__mc33880_set()` to update one bit and write the new byte.

## Control Flow
`mc33880_probe()` validates platform data and a non-zero GPIO base, forces `spi->bits_per_word` to 8, calls `spi_setup()`, allocates state, initializes the GPIO chip with only a `.set` callback, and writes an all-zero byte twice before registering the chip. The driver registers via `subsys_initcall()` so these GPIOs are available before later subsystem users. Removal unregisters the chip and destroys the mutex.

## Dependencies
The driver depends on legacy `struct mc33880_platform_data` from `<linux/spi/mc33880.h>`, SPI core support, and gpiolib. It does not use OF, ACPI, IRQs, or direction/get callbacks. `can_sleep` is true because setting a GPIO performs SPI I/O.

## Integration Points
Board files must provide platform data with a fixed GPIO base. Consumers can only drive output state through gpiolib; the hardware is represented as eight GPIOs starting at `pdata->base`. The driver is named `"mc33880"` for SPI modalias matching.

## Risks
There is no get or direction callback, so consumers that require reading or explicit direction configuration may fail or rely on GPIO core defaults. Requiring platform data and a fixed base makes the driver unsuitable for pure firmware-described systems without board glue. Any SPI write failure on set is returned to gpiolib but leaves the local cache already modified.

## Test/Build Signals
Build requires SPI, gpiolib, and the MC33880 platform data header. Runtime validation is mostly probe-time SPI setup plus the two initial writes; a healthy setup registers eight sleeping GPIO outputs and allows toggling each output while monitoring SPI write success.
