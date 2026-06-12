# Research: sources/linux/include/linux/input/elan-i2c-ids.h

## Purpose
Centralizes ACPI and device ID data for Elan I2C input devices.

## Important APIs/Data Structures
Defines ID tables/macros used by Elan I2C driver matching.

This header is declaration-light; its importance is the stable include point and the constants or external declarations described above.

## Control Flow
Bus matching compares firmware/device IDs against the table so the correct Elan driver binds.

## Dependencies
- Direct includes: `linux/mod_devicetable.h`.

## Integration Points
Used by Elan I2C touchpad/touchscreen drivers and ACPI/I2C matching infrastructure.

## Risks
ID omissions prevent supported hardware from binding; incorrect IDs can bind the driver to incompatible devices.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes. For input headers, useful runtime signals are correct evdev capability bits, key/axis ranges, and suspend/resume or wakeup behavior on affected drivers.
