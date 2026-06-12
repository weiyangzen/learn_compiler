# Research: sources/linux/drivers/video/backlight/rt4831-backlight.c

## Purpose
This file implements the Richtek RT4831 backlight subdriver. It configures backlight PWM/OVP/OCP/channel settings via a parent regmap and exposes RT4831 brightness through the Linux backlight core.

## Important APIs and Data Structures
`struct rt4831_priv` stores device, regmap, and backlight device pointers. Register constants define configuration, brightness, enable, and option registers. `rt4831_bl_ops` provides `.update_status` and `.get_brightness`.

`rt4831_parse_backlight_properties()` reads common brightness properties and vendor properties: `richtek,pwm-enable`, `richtek,bled-ovp-sel`, `richtek,bled-ocp-microamp`, and mandatory `richtek,channel-use`.

## Control Flow
Probe allocates private state, gets the parent regmap, parses and applies hardware properties, registers a raw linear backlight, calls `backlight_update_status()`, and stores driver data. Remove forces brightness to zero and updates hardware.

Brightness updates write the 11-bit brightness value minus one into low/high dimming bytes when brightness is nonzero, then update the enable bit. Brightness reads check the enable bit first, then reconstruct brightness from the dimming registers.

## Dependencies
The driver depends on the RT4831 parent MFD providing a regmap, device property APIs, backlight core, OF match data, bit operations, and DT binding constants from `dt-bindings/leds/rt4831-backlight.h`.

## Integration Points
It binds to `richtek,rt4831-backlight` as a platform child of the RT4831 MFD. Display consumers use the backlight class, while electrical channel selection and protection thresholds come from firmware properties.

## Risks
`richtek,channel-use` is mandatory and invalid zero values abort probe. Brightness zero does not rewrite dimming registers, only disables output; the previous value remains for re-enable. OCP values are clamped and rounded up, so actual protection can differ from requested. Register layout assumes parent regmap byte ordering and bulk access behavior match the device.

## Test and Build Signals
Build with regmap, backlight, and RT4831 binding headers. Runtime tests should cover missing channel-use, invalid OVP/OCP boundaries, get/set brightness round trips, remove-time disable, and sysfs brightness values from zero through maximum 2048.
