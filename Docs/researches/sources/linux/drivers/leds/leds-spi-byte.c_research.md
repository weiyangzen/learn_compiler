# Research: sources/linux/drivers/leds/leds-spi-byte.c

## Purpose
This SPI LED driver supports devices controlled by writing one brightness byte on MOSI. The implemented compatible is `ubnt,acb-spi-led`.

## Important APIs/Data Structures
`struct spi_byte_chipdef` defines the off and maximum byte values for a device. `struct spi_byte_led` stores the class device, SPI device, LED name buffer, mutex, and chip definition. Brightness writes use `spi_write()`.

## Control Flow
`spi_byte_probe()` requires exactly one child LED node, allocates state, initializes the mutex, obtains match data, sets the LED max brightness from chip definition, handles default state, writes the initial byte, and registers the LED with `devm_led_classdev_register_ext()`. Runtime `spi_byte_brightness_set_blocking()` adds the off-value offset to requested brightness and writes one byte under the mutex.

## Dependencies
The file depends on the SPI core, LED class, firmware node/property APIs, mutexes, and OF match data.

## Integration Points
A child firmware node supplies LED naming/properties through `led_init_data`. The SPI device compatible supplies protocol limits through `of_device_id.data`. User space controls the LED via standard brightness sysfs.

## Risks
Only steady brightness mode is implemented, despite hardware comments describing pulse and blink modes. Probe ignores the return value from the initial brightness write. Match data is assumed non-null. The child count requirement prevents multi-LED devices.

## Test/Build Signals
Build with SPI and LED support. Runtime checks should validate child count enforcement, max brightness of `0x3f`, default-on initialization, and exact one-byte SPI writes for brightness changes.
