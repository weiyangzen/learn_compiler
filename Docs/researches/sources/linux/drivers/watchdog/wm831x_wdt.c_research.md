# Research: sources/linux/drivers/watchdog/wm831x_wdt.c

## Purpose
This file implements the watchdog driver for WM831x PMICs using the generic watchdog core. It controls watchdog enable, disable, ping, timeout, and optional platform-data watchdog action configuration through the WM831x register API.

## Important APIs/data structures
`struct wm831x_wdt_drvdata` contains the embedded `watchdog_device`, parent `struct wm831x`, mutex, and an unused `update_state` field. Timeout choices are encoded in `wm831x_wdt_cfgs[]`, mapping seconds to `WDOG_TO` register values. Watchdog ops are start, stop, ping, and set_timeout.

## Control flow
Probe reads watchdog status, warns if debug pause is set, allocates driver data, initializes watchdog metadata, applies nowayout, reads the current timeout field, optionally writes platform-data primary/secondary/software action settings, and registers the watchdog. Start/stop unlock protected registers, set or clear `WM831X_WDOG_ENA`, then relock. Ping requires the watchdog reset source to support software update, sets `WM831X_WDOG_RESET`, and writes the watchdog register under security unlock. Set_timeout validates an exact supported timeout and updates the timeout bits.

## Dependencies
It depends on the WM831x MFD core, WM831x platform data and watchdog register definitions, platform bus binding, watchdog core APIs, mutexes, and protected-register unlock/lock helpers.

## Integration points
The driver binds as `wm831x-watchdog` under the WM831x MFD device. Userspace interacts through the standard watchdog core device. Board files or platform data can configure watchdog reset source and primary/secondary actions.

## Risks
Only exact timeout values in the table are accepted, including the 33 second alias for an actual 32.768 second setting. Ping fails if hardware is not configured for software reset source. Protected-register unlock failures must not leave the chip unlocked. Platform data can alter reset behavior in ways that affect system recovery.

## Test/build signals
Build requires WM831x MFD and watchdog core. Runtime tests should validate timeout table behavior, start/stop under nowayout and normal modes, ping with supported and unsupported reset source, platform-data action programming, and registration under the MFD parent.
