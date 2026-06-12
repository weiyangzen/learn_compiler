# Research: sources/linux/drivers/hwmon/nsa320-hwmon.c

## Purpose
This file implements a small platform hwmon driver for the ZyXEL NSA320 MCU. It bit-bangs three GPIOs to read a factory-programmed Holtek MCU that reports system temperature and chassis fan speed.

## Important APIs/data structures
- `struct nsa320_hwmon` stores the GPIO descriptors, cached MCU word, last update time, and a mutex protecting the GPIO transaction.
- `nsa320_hwmon_update()` performs the active/clock/data GPIO protocol, validates the magic byte, caches successful 32-bit readings for one second, and returns an errno on invalid data.
- `temp1_input_show()` and `fan1_input_show()` decode temperature in millidegrees C and fan speed in RPM.
- `nsa320_groups` exposes `temp1_label`, `temp1_input`, `fan1_label`, and `fan1_input`.

## Control flow
Probe obtains `act`, `clk`, and `data` GPIOs, initializes the update mutex, and registers a hwmon device with static attribute groups. A sysfs read calls `nsa320_hwmon_update()`, which either returns the cached word or performs a fresh 32-clock transaction with required sleeps, then the attribute handler extracts temperature or fan fields.

## Dependencies
The driver depends on platform device binding, OF compatible matching, GPIO descriptor APIs, hwmon/hwmon-sysfs helpers, jiffies, sleep/delay APIs, and a board-specific MCU protocol.

## Integration points
It binds to device-tree compatible `zyxel,nsa320-mcu` as a platform driver named `nsa320-hwmon`. It integrates only with hwmon sysfs; there is no generic chip-info callback layer, interrupt path, or writable control surface.

## Risks
The GPIO protocol is timing-sensitive and intentionally uses long delays; reducing them can make reads unreliable. The cached `mcu_data` is an unsigned long, while invalid reads return negative `s32` values, so the magic byte must remain below `0x80` as documented. Any GPIO polarity or device-tree naming mismatch prevents probe or yields invalid data.

## Test/build signals
Build signals require GPIO descriptors, platform, OF, and hwmon support. Runtime signals include successful GPIO acquisition, raw MCU data beginning with `0x55`, one-second cache behavior, temperature scaling by 100 millidegrees per raw tenth-degree unit, and fan speed scaling by 100 RPM per raw count.
