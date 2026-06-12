# Research: sources/linux/drivers/watchdog/bcm47xx_wdt.c

## Purpose
This driver supports Broadcom BCM47xx watchdog hardware through platform data callbacks. It chooses between direct hardware timeout mode and a software timer layer when the hardware maximum timeout is too short.

## Important APIs/Data Structures
The driver operates on `struct bcm47xx_wdt` from `<linux/bcm47xx_wdt.h>`, which provides `timer_set()`, `timer_set_ms()`, `max_timer_ms`, `soft_timer`, `soft_ticks`, and an embedded watchdog device. There are separate operation sets: `bcm47xx_wdt_hard_ops` for direct hardware use and `bcm47xx_wdt_soft_ops` for software-assisted long timeouts. Restart is handled by `bcm47xx_wdt_restart()`.

## Control Flow
Probe retrieves platform data, decides whether software mode is needed by comparing `max_timer_ms` with a 60-second threshold, assigns the appropriate ops, initializes timeout from the module parameter, applies nowayout and restart priority, stops on reboot, and registers the watchdog. In hard mode, ping programs the full timeout directly. In soft mode, userspace ping resets an atomic software countdown, and a kernel timer refreshes hardware every second until the countdown expires.

## Dependencies
The file depends on platform data supplied by board code or another platform layer, Linux timers and jiffies for soft mode, module parameters, and watchdog core APIs.

## Integration Points
It is selected by `BCM47XX_WDT` and built as `bcm47xx_wdt.o`. The source integrates with the board-specific platform data contract rather than OF resources or direct register definitions.

## Risks
No platform data means probe fails with `-ENXIO`. Soft mode depends on timer scheduling to keep hardware alive. Hard mode timeout is limited by `max_timer_ms / 1000`, while soft mode is capped at 255 seconds. The driver does not directly validate callback behavior.

## Test/Build Signals
Build signals include `CONFIG_BCM47XX_WDT` selecting `WATCHDOG_CORE`. Runtime signals include probe selecting hard or soft mode appropriately, timeout parameter rejection outside mode-specific limits, soft timer deletion on stop/error, restart setting hardware timer to one tick, and watchdog registration with restart priority 64.
