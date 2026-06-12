# Research: sources/linux/drivers/video/backlight/led_bl.c

## Purpose
`led_bl.c` adapts one or more LED class devices into a backlight device. It allows firmware-defined brightness tables and coordinated updates across multiple LEDs.

## Important APIs/Data Structures
`struct led_bl_data` stores LED classdev pointers, optional brightness levels, max/current level, and enabled state. `led_bl_ops` implements update status. Probe helpers parse `leds` phandles and optional `brightness-levels` from firmware.

## Control Flow
Probe resolves all referenced LEDs, parses brightness levels or derives max brightness from the LED devices, registers a platform backlight, sets an initial level, and applies it. Updates compute the target level from backlight state; zero powers all LEDs off, while nonzero maps through the levels table and writes each LED brightness.

## Dependencies
It depends on LED class APIs, firmware/OF helpers, platform devices, memory-managed resources, and the backlight subsystem.

## Integration Points
Device tree compatible `led-backlight` connects existing LED providers to a backlight consumer. Userspace writes one backlight brightness and the driver fans it out to all LED class devices.

## Risks
The driver must coordinate with other consumers of the same LED class devices; external LED brightness changes can race conceptually with backlight control. Brightness tables must be sorted and valid or probe fails.

## Test/Build Signals
Build requires LED and backlight class support. Runtime signals include successful LED lookup, a registered backlight, monotonic brightness table behavior, and LEDs forced off during backlight blank/suspend states.
