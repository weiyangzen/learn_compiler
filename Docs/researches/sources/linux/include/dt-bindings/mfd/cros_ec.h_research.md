# Research: sources/linux/include/dt-bindings/mfd/cros_ec.h

## Purpose
Provides typed PWM channel IDs for the Chromium OS Embedded Controller MFD binding.

## Important APIs/Data Structures
The constants define keyboard backlight and display backlight PWM channels, plus `CROS_EC_PWM_DT_COUNT` as the number of typed channels.

## Control Flow
No runtime flow exists here. DTS users encode a channel ID; the cros-ec PWM provider maps it to the corresponding EC-controlled backlight channel.

## Dependencies
Self-contained; depends semantically on the ChromeOS EC PWM channel contract.

## Integration Points
Used by ChromeOS EC device-tree nodes and PWM consumers such as keyboard or panel backlight descriptions.

## Risks
The IDs are small and channel-specific. Swapping them can make display and keyboard brightness controls target the wrong EC function.

## Test/Build Signals
Signals include dtc success, PWM lookup by consumers, and visible brightness control on the intended backlight device.
