# Research: sources/linux/drivers/video/backlight/jornada720_bl.c

## Purpose
`jornada720_bl.c` provides backlight support for HP Jornada 710/720/728 systems. It sends brightness and on/off commands through the platform-specific SSP communication path.

## Important APIs/Data Structures
The driver defines max/default brightness constants and `jornada_bl_ops` for get/update. It uses Jornada SSP helpers and tracks brightness in backlight core properties rather than a private structure.

## Control Flow
Probe registers a raw backlight with max 255 and default 25, stores it in platform data, and applies the default. `jornada_bl_update_status()` maps blanking, suspend, and zero brightness to an off command; otherwise it sends the requested brightness through SSP and enables the backlight. `jornada_bl_get_brightness()` queries the hardware through SSP and returns zero if the display is disabled.

## Dependencies
It depends on Jornada machine headers, SSP communication helpers, platform-device registration, and the backlight class.

## Integration Points
The platform driver name is `jornada_bl`. Userspace controls brightness via the raw backlight interface, while platform firmware/hardware receives SSP commands.

## Risks
The hardware protocol is platform-specific and error paths are limited. `get_brightness()` depends on live SSP reads and may return zero for disabled state even if a nonzero brightness is requested in core properties.

## Test/Build Signals
Build requires Jornada platform support. Runtime signals are backlight class creation, SSP command success, visible brightness changes, and correct off/on behavior under blanking or suspend.
