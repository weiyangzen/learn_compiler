# Research: sources/linux/include/linux/leds-bd2802.h

## Purpose
`leds-bd2802.h` defines minimal platform data for the ROHM BD2802 RGB LED driver.

## Important APIs/Data Structures
`struct bd2802_led_platform_data` contains one `u8 rgb_time` field that encodes RGB timing behavior. The `RGB_TIME(slopedown, slopeup, waveform)` macro packs slope-down, slope-up, and waveform fields into a register-style byte.

## Control Flow
The file has no runtime logic. Platform code computes or provides `rgb_time`, and the BD2802 driver consumes it during device setup.

## Dependencies
The header assumes `u8` is visible from surrounding includes. It does not include `linux/types.h` itself.

## Integration Points
Board files or platform-device descriptions for the BD2802 driver include this header to pass timing configuration to the LED driver.

## Risks
The bit-packing macro does not mask inputs; out-of-range slope or waveform values can corrupt adjacent fields. Include-order dependence for `u8` can break isolated compilation.

## Test/Build Signals
Build with BD2802 driver users. Runtime signals include correct RGB timing register values, LED waveform behavior, and probe with platform data.
