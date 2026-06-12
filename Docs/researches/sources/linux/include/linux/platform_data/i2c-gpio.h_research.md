# Research: sources/linux/include/linux/platform_data/i2c-gpio.h

## Purpose
This header defines platform data for the GPIO bit-banged I2C adapter. It configures timing, timeout, open-drain behavior, output-only pins, and nonstandard missing-pullup cases.

## Important APIs/data structures
- `struct i2c_gpio_platform_data` contains `udelay`, `timeout`, and bitfields describing SDA/SCL open-drain, output-only, and no-pullup behavior.
- The documented SCL frequency relationship is `500 / udelay` kHz.

## Control flow
Platform setup supplies electrical and timing characteristics. The i2c-gpio driver toggles GPIO lines with the requested delay, handles clock stretching until timeout, and chooses whether to emulate open-drain or actively drive pins according to the bitfields.

## Dependencies
The header is self-contained and intentionally does not name GPIO descriptors; those resources are supplied by the platform device or firmware path.

## Integration points
Board files, GPIO resources, and the software I2C adapter driver integrate through this pdata for legacy platform descriptions.

## Risks
Incorrect open-drain/no-pullup flags can electrically conflict with the bus or violate I2C signaling. Too small `udelay` or timeout values can break slow devices; too large values reduce bus performance.

## Test/build signals
Build signals include i2c-gpio driver compilation with the pdata. Runtime validation should scan the bus, exercise clock-stretching devices if present, and confirm line levels for open-drain/output-only configurations.
