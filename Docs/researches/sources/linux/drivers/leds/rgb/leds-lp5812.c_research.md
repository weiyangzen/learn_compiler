# Research: sources/linux/drivers/leds/rgb/leds-lp5812.c

## Purpose
This I2C driver supports the TI LP5812 4x3 matrix RGB LED driver, including direct and scan/mix drive modes, single-color LEDs, and multicolor LEDs.

## Important APIs/Data Structures
The implementation uses `struct lp5812_chip`, `struct lp5812_led`, and `struct lp5812_led_config` from `leds-lp5812.h`. `chip_mode_map[]` maps human-readable scan mode strings to drive mode and scan order bitfields. Low-level access is custom `i2c_transfer()` read/write logic because register address bits are encoded into the I2C address.

## Control Flow
Probe requires an OF node, parses LED channel configuration and optional `ti,scan-mode`, allocates LED runtime state, initializes the device, then registers LEDs. Initialization waits for device stability, enables the chip, configures safety thresholds, parses and writes drive mode/scan order, and applies config updates. LED parsing supports either a single LED node or child color-channel nodes. Registration initializes single or multicolor class devices, writes max current to auto/manual current registers, puts channels in manual mode, and enables LED outputs. Brightness callbacks write manual PWM registers for single or calculated multicolor channel brightness.

## Dependencies
The driver depends on I2C, OF, mutexes, LED class, LED multicolor class, and its local header. It matches `ti,lp5812`.

## Integration Points
DT supplies LED nodes, channel `reg`, optional `label`, `led-max-microamp`, `color`, and controller `ti,scan-mode`. LED class registration is devm-managed; remove disables LED outputs and the chip.

## Risks
Drive mode strings are numerous and exact; invalid strings fail probe. The driver stores LED pointers in `dev->platform_data` after registration, which is unusual and can collide with other expectations. It does not set explicit max brightness on registered class devices in this file. Current conversion divides microamps by 100 without range validation. Register update errors are reported through status bit returns and may be easy to misinterpret.

## Test/Build Signals
Build with I2C and multicolor LED class. Runtime tests should cover direct and scan/mix modes, single and multicolor DT layouts, custom I2C address encoding, manual PWM brightness writes, current programming, config update error status, and remove-time disable.
