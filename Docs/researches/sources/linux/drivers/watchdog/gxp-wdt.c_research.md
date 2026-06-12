# Research: sources/linux/drivers/watchdog/gxp-wdt.c

## Purpose
This file implements the HPE GXP watchdog timer. The watchdog uses register offsets within a timer block provided by a parent driver through platform data.

## Important APIs/data structures
`struct gxp_wdt` stores the shared base pointer and embedded watchdog device. Register offsets identify the watchdog counter and control byte. `gxp_wdt_enable_reload` sets enable and reload bits. Watchdog ops cover start, stop, ping, set_timeout, get_timeleft, and restart.

## Control flow
Probe allocates state, takes the MMIO base from `dev->platform_data`, initializes watchdog core metadata with a max hardware heartbeat, applies compile-time nowayout, checks whether hardware is already enabled, sets restart priority, and registers the watchdog. Start writes timeout ticks and enables/reloads. Stop clears enable. Set_timeout updates user timeout and writes a capped hardware count. Ping sets enable/reload bits. Restart writes a one-tick count, reloads, and waits briefly.

## Dependencies
The driver depends on platform device creation by the GXP timer driver, MMIO byte/word accessors, watchdog core, and delay helpers.

## Integration points
It binds as platform driver `gxp-wdt`. The parent timer driver owns the broader register area and passes the base address privately because the timer/watchdog registers are interleaved.

## Risks
The base pointer is trusted platform data, not a mapped resource owned by this driver. `watchdog_set_nowayout` uses `WATCHDOG_NOWAYOUT` directly rather than a module parameter. Timeout conversion uses 100 ticks per second and caps hardware reload to max heartbeat.

## Test/build signals
Build requires the parent platform creation path. Runtime testing should cover already-running detection, timeout cap behavior, restart path, stop-on-reboot, and interaction with the timer driver's shared register mapping.
