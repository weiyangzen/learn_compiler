# Research: sources/linux/drivers/watchdog/loongson1_wdt.c

## Purpose
Loongson 1/2K watchdog driver for simple MMIO watchdog hardware. It supports variant-specific register width/clock data, start/stop/ping, restart, and PM restoration.

## Important APIs/data structures
- `struct ls1x_wdt_pdata` provides variant clock rate and register width details.
- `struct ls1x_wdt_drvdata` holds watchdog_device, base address, and variant data.
- `ls1x_wdt_ops` implements start, stop, ping, set_timeout, and restart.
- Module parameters: `heartbeat` and `nowayout`.

## Control flow
Probe maps MMIO, selects OF match data, initializes watchdog limits from variant data and requested heartbeat, sets nowayout, and registers the watchdog. Set-timeout converts seconds to register value. Start writes timeout and enable state. Ping reloads the programmed count. Stop disables the watchdog. Restart sets a minimal timeout and starts the watchdog. Suspend stops active watchdogs; resume restarts them when active.

## Dependencies
Depends on platform MMIO resources, OF match data for Loongson variants, watchdog core, and PM callbacks.

## Integration points
Matches Loongson watchdog compatibles and registers as a platform driver. It integrates restart through watchdog ops and PM through simple dev PM callbacks.

## Risks
Variant data must match register width and clock rate or timeout conversion will be wrong. Suspend stop/start behavior must reflect hardware state and watchdog core active status. Restart spins/waits for hardware reset after programming a short timeout.

## Test/build signals
Build with Loongson platform, OF, PM, and watchdog support. Runtime checks include timeout conversion, start/stop/ping, restart reset, and active-watchdog suspend/resume.
