# Research: sources/linux/drivers/leds/rgb/leds-lp5812.h

## Purpose
This local header defines LP5812 register addresses, bit encodings, mode structures, and driver-private data structures shared by the LP5812 C file.

## Important APIs/Data Structures
It declares register constants for enable, device config, command update, LED enable, fault/status, manual/auto DC, and manual PWM ranges. It defines `enum control_mode`, `enum dimming_type`, `union lp5812_scan_order`, `union lp5812_drive_mode`, `struct lp5812_mode_mapping`, `struct lp5812_led_config`, `struct lp5812_chip`, and `struct lp5812_led`.

## Control Flow
The header has no executable control flow. Its bitfield unions are populated by `leds-lp5812.c` parsing logic and then written to device configuration registers.

## Dependencies
It includes Linux I2C, LED, LED multicolor, mutex, sysfs, delay, and type headers. It is protected by `_LP5812_H_`.

## Integration Points
The C implementation includes this header for all register definitions and private state shapes. DT parsing fills `lp5812_led_config`, while runtime callbacks use `lp5812_chip` and `lp5812_led`.

## Risks
Bitfield layout in C is compiler-defined enough to warrant care when mapping directly to register bytes, although the driver uses one-byte unions. Array sizes use `LED_COLOR_ID_MAX`, so invalid color counts from firmware can overflow if not guarded by the C file. Constants for fault clearing and reset are defined but not all are used by the current implementation.

## Test/Build Signals
Build validation is compile success of `leds-lp5812.c`. Review should ensure register constants match the datasheet and that bitfield values produce the expected bytes for each supported mode string.
