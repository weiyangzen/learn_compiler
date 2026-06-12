# Research: sources/linux/drivers/watchdog/bcm7038_wdt.c

## Purpose
This driver supports Broadcom BCM7038/BCM63xx-style watchdog blocks used in set-top-box and related SoCs. It programs a timeout register and uses two-command start/stop sequences.

## Important APIs/Data Structures
`struct bcm7038_watchdog` stores MMIO base, watchdog device, clock rate, and optional clock. Important functions are `bcm7038_wdt_set_timeout_reg()`, `bcm7038_wdt_ping()`, `bcm7038_wdt_start()`, `bcm7038_wdt_stop()`, `bcm7038_wdt_set_timeout()`, `bcm7038_wdt_get_timeleft()`, and suspend/resume callbacks. Endian-aware register helpers abstract MIPS big-endian behavior.

## Control Flow
Probe allocates state, maps registers, obtains an optional named clock from platform data, falls back to 27 MHz if no usable clock is available, initializes watchdog limits, arranges stop-on-reboot/unregister, and registers the watchdog. Start writes the timeout register then sends start commands `0xff00` and `0x00ff`. Stop sends `0xee00` and `0x00ee`. Timeout changes stop, update `wdd->timeout`, and restart because the hardware cannot modify timeout while running. Suspend stops active watchdogs; resume restarts them.

## Dependencies
The file depends on platform devices, OF or platform-device id matching, MMIO, optional clock APIs, optional platform data from `<linux/platform_data/bcm7038_wdt.h>`, PM helpers, and watchdog core.

## Integration Points
It is selected by `BCM7038_WDT` and built as `bcm7038_wdt.o`. OF compatibles include `"brcm,bcm6345-wdt"` and `"brcm,bcm7038-wdt"`, with platform id `"bcm63xx-wdt"` for non-OF users.

## Risks
Fallback to the default 27 MHz clock can produce wrong timeout behavior if hardware uses a different rate. Timeout changes briefly stop the watchdog. The register helpers have architecture/endian-specific behavior for MIPS big-endian platforms.

## Test/Build Signals
Build signals include `CONFIG_BCM7038_WDT` selecting `WATCHDOG_CORE`. Runtime signals include successful registration with min timeout 1, `max_timeout` derived from rate, start/stop command sequences visible on MMIO, time-left reading from the command register, and suspend/resume preserving active watchdog state.
