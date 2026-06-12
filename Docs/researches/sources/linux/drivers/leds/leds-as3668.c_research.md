# Research: sources/linux/drivers/leds/leds-as3668.c

## Purpose
This I2C driver supports the AS3668 LED controller with up to four current outputs. It registers one LED class device for each firmware child channel.

## Important APIs/Data Structures
`struct as3668` contains the I2C client and fixed LED array. `struct as3668_led` stores its classdev, chip pointer, firmware node, channel id, current register, and mode mask. Register macros describe chip ID, current mode, and per-channel current registers.

## Control Flow
Probe reads and validates the chip ID, turns all current outputs off, zeroes initial current registers, then parses firmware children. `as3668_dt_init()` validates each `reg` value, fills channel register/mask data, sets `max_brightness = U8_MAX`, assigns brightness callbacks, and registers each LED with firmware naming. Brightness set first toggles channel mode, then writes the current register. Remove turns all channels off.

## Dependencies
It depends on I2C SMBus transfers, firmware child nodes, LED class, bitfield helpers, and the uleds/LED UAPI definitions for brightness constants.

## Integration Points
Device tree compatible strings match the I2C device, while child nodes define channel indices and LED names. The LED core invokes get/set callbacks through sysfs or triggers.

## Risks
Brightness writes use non-blocking `brightness_set` but perform I2C SMBus operations, which can sleep; this is a notable callback-context concern. Channel validation must prevent duplicate or out-of-range firmware entries.

## Test/Build Signals
Build with I2C and LED class enabled. Runtime checks should cover chip-ID mismatch failure, all-current-off initialization, per-channel registration, brightness readback from current registers, and remove-time channel shutdown.
