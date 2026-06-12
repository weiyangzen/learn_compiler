# Research: sources/linux/drivers/watchdog/ath79_wdt.c

## Purpose
This legacy driver supports the built-in watchdog on Atheros AR71xx/AR724x/AR913x SoCs. It exposes `/dev/watchdog` through a miscdevice and programs simple timer/control MMIO registers.

## Important APIs/Data Structures
Important helpers are `ath79_wdt_keepalive()`, `ath79_wdt_enable()`, `ath79_wdt_disable()`, `ath79_wdt_set_timeout()`, and file operations `ath79_wdt_open()`, `ath79_wdt_release()`, `ath79_wdt_write()`, and `ath79_wdt_ioctl()`. Global state includes `wdt_base`, `wdt_clk`, `wdt_freq`, `timeout`, `max_timeout`, `boot_status`, and `wdt_flags`.

## Control Flow
Probe maps the watchdog resource, enables the `"wdt"` clock, computes max timeout from the 32-bit timer and clock rate, normalizes the module timeout, reads reset cause from the control register, and registers `/dev/watchdog`. Open enables full-chip-reset action after writing the timer. Writes refresh and optionally arm magic close. Ioctls handle support/status/bootstatus/keepalive/timeout. Release disables only after magic close; unexpected close refreshes and leaves the watchdog running. Shutdown disables the watchdog.

## Dependencies
The file depends on platform/OF probing, MMIO, clock APIs, miscdevice registration, user-copy helpers, and legacy watchdog ioctl constants.

## Integration Points
It is selected by `ATH79_WDT` and built as `ath79_wdt.o`. The OF compatible is `"qca,ar7130-wdt"`. Userspace integration is the legacy `/dev/watchdog` ABI.

## Risks
The driver uses global singleton state and the global watchdog misc minor. Timer programming depends on a nonzero clock rate. The enable path includes a required microsecond delay before setting reset action. Boot status only reports the hardware last-reset bit.

## Test/Build Signals
Build signals include `CONFIG_ATH79_WDT`. Runtime signals include successful clock enable, valid `max_timeout`, `WDIOC_GETBOOTSTATUS` reporting `WDIOF_CARDRESET` after watchdog reset, magic-close behavior, and shutdown writing `WDOG_CTRL_ACTION_NONE`.
