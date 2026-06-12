# Research: sources/linux/drivers/watchdog/apple_wdt.c

## Purpose
This driver supports the watchdog block in Apple SoCs. It uses WD1 for normal system reset and watchdog service, while comments document WD0/WD2 capabilities for possible future pretimeout work.

## Important APIs/Data Structures
`struct apple_wdt` contains a watchdog device, MMIO register base, and reference clock rate. Operations are `apple_wdt_start()`, `apple_wdt_stop()`, `apple_wdt_ping()`, `apple_wdt_set_timeout()`, `apple_wdt_get_timeleft()`, and `apple_wdt_restart()`. `apple_wdt_ops` and `apple_wdt_info` expose standard watchdog-core functionality.

## Control Flow
Probe allocates state, maps registers, enables the clock, validates nonzero clock rate, computes `max_hw_heartbeat_ms`, detects already-running hardware through WD1 control, initializes timeout, programs bite time, sets restart priority, and registers the watchdog. Start resets WD1 current time and enables reset. Ping writes current time to zero. Set-timeout programs the bite register, clamping hardware interval to `max_hw_heartbeat_ms` while preserving the requested watchdog-core timeout. Restart arms WD1 for immediate reset and waits about 150 ms.

## Dependencies
The driver depends on platform devices, devicetree match `"apple,wdt"`, MMIO access, clock APIs, watchdog core, and delay helpers.

## Integration Points
It is selected by `APPLE_WATCHDOG` and built as `apple_wdt.o`. It integrates with watchdog userspace through the core and with kernel restart handling via `.restart` and priority 128. Suspend/resume stops and restarts active or boot-running hardware.

## Risks
Timeout math depends directly on clock rate and 32-bit MMIO bite/current registers. `apple_wdt_set_timeout()` can accept a requested timeout larger than hardware heartbeat and rely on framework pings. Suspend stops even hardware-running watchdogs and resume restarts them, so sleep behavior is policy-sensitive.

## Test/Build Signals
Build signals include `CONFIG_APPLE_WATCHDOG` selecting `WATCHDOG_CORE`. Runtime signals include clock acquisition, correct detection of `WDOG_HW_RUNNING`, watchdog registration, `get_timeleft` returning bite-current divided by clock rate, restart causing reset through WD1, and resume restoring active watchdog operation.
