# Research: sources/linux/drivers/net/phy/aquantia/aquantia_hwmon.c

## Purpose

This file provides optional hwmon support for Aquantia PHY temperature sensors. It exposes current temperature, threshold registers, and thermal alarm status through the Linux hwmon interface.

## Important APIs/Data Structures

- `aqr_hwmon_ops` supplies `is_visible`, `read`, and `write` callbacks.
- `aqr_hwmon_info[]` advertises a chip channel and a temperature channel with input, min/max, critical, low-critical, and alarm attributes.
- `aqr_hwmon_get()` converts signed 16-bit register values from 1/256 degree Celsius units into millidegrees Celsius.
- `aqr_hwmon_set()` validates and writes threshold values.
- `aqr_hwmon_probe()` registers the hwmon device with a sanitized name derived from the MDIO device name.

## Control Flow

Visibility only allows temperature attributes. Reads verify sensor validity for `hwmon_temp_input`, then read either the live temperature register, threshold provision registers, or alarm bits from `VEND1_GENERAL_STAT1`. Writes are accepted only for programmable threshold attributes and rejected for input or alarm attributes.

## Dependencies

The implementation is compiled only when `CONFIG_HWMON` is reachable through the Aquantia Makefile and header guard. It depends on phylib MMD access, hwmon core APIs, character classification for name sanitization, and thermal register definitions in `aquantia.h`.

## Integration Points

`aquantia_main.c` calls `aqr_hwmon_probe()` unconditionally; `aquantia.h` supplies a stub when hwmon is unavailable. Registered hwmon devices use the `phy_device` as drvdata so callbacks can perform MDIO reads and writes.

## Risks

Temperature input returns `-EBUSY` when the validity bit is clear, so user space must tolerate transient unavailable reads. Threshold writes reject values outside signed 8-bit Celsius range represented in millidegrees. Sanitizing the device name removes nonalphanumeric characters, which may collapse names if bus naming is unusual.

## Test/Build Signals

Build signals include successful Aquantia builds with `CONFIG_HWMON=y/m` and absence of this object with `CONFIG_HWMON=n`. Runtime signals include a registered hwmon device, readable temperature input when valid, writable threshold files, and alarm bits reflecting `VEND1_GENERAL_STAT1`.
