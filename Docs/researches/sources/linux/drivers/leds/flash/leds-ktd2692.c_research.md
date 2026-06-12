# Research: sources/linux/drivers/leds/flash/leds-ktd2692.c

## Purpose
This platform driver supports the Kinetic KTD2692 flash LED controller over the LED ExpressWire protocol. It exposes torch/movie brightness and flash strobe control through the LED flash class.

## Important APIs/Data Structures
- `struct ktd2692_context` stores the LED flash class device, ExpressWire properties, GPIOs, regulator, mutex, and mode/current state.
- `struct ktd2692_led_config_data` stores parsed movie current, flash current, timeout, and derived brightness maximum.
- `ktd2692_timing` defines ExpressWire timing parameters.
- Runtime callbacks include `ktd2692_led_brightness_set`, `ktd2692_led_flash_strobe_set`, and `ktd2692_led_flash_timeout_set`.
- `ktd2692_setup` programs default low-voltage protection, flash timeout, movie current threshold, movie current, and mode settings.

## Control Flow
Probe allocates state, attaches ExpressWire timing, parses the parent and first LED child node, claims `ctrl` and optional `aux` GPIOs, enables optional `vin` regulator with a devm cleanup action, reads LED current and timeout limits, initializes flash timeout/current ranges, assigns LED callbacks, registers `led_classdev_flash`, and programs the controller. Remove unregisters the flash class device and destroys the mutex.

## Dependencies
The driver depends on OF, `GPIOLIB`, optional regulator support, LED flash class, platform devices, and `LEDS_EXPRESSWIRE`. Kconfig selects `LEDS_EXPRESSWIRE`.

## Integration Points
The OF compatible is `kinetic,ktd2692`. Resources include `ctrl-gpios`, optional `aux-gpios`, optional `vin` regulator, and one child LED node with `led-max-microamp`, `flash-max-microamp`, and `flash-max-timeout-us`. It imports the `EXPRESSWIRE` namespace.

## Risks
Protocol timing and GPIO pulse counts are hardware-sensitive. The driver requires all child current/timeout properties and fails probe when they are absent. Optional regulator enable failures are logged, but the driver proceeds without returning that failure in the parsed path. No V4L2 integration is present in this file.

## Test/Build Signals
Build with `CONFIG_LEDS_KTD2692` and ExpressWire support. Runtime signals include successful `ctrl` GPIO acquisition, LED flash class registration, ExpressWire writes during setup and mode changes, and strobe timeout updates through LED flash sysfs attributes.
