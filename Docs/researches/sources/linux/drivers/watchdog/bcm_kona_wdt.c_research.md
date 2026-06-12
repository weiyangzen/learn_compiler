# Research: sources/linux/drivers/watchdog/bcm_kona_wdt.c

## Purpose
This driver supports the Broadcom Kona secure watchdog. It configures watchdog resolution, timeout count, enable, and system-reset enable bits, with optional debugfs reporting.

## Important APIs/Data Structures
`struct bcm_kona_wdt` stores MMIO base, resolution, spinlock, and optional debugfs state. Important functions include `secure_register_read()`, `bcm_kona_wdt_ctrl_reg_modify()`, `bcm_kona_wdt_set_resolution_reg()`, `bcm_kona_wdt_set_timeout_reg()`, `bcm_kona_wdt_set_timeout()`, `bcm_kona_wdt_get_timeleft()`, `bcm_kona_wdt_start()`, `bcm_kona_wdt_stop()`, and optional debug helpers. `bcm_kona_wdt_wdd` is a static watchdog device.

## Control Flow
Probe allocates state, maps MMIO, sets default resolution 4, writes the resolution field, stores driver data, programs the initial timeout without enabling reset, arranges stop-on-reboot/unregister, registers the watchdog, and creates debugfs entries if enabled. Start writes count plus enable and system-reset bits. Stop clears enable and reset bits. Reads poll until the hardware load flag clears, masking reserved bits before returning register values.

## Dependencies
The driver depends on platform/OF probing, MMIO, spinlocks, watchdog core, optional debugfs, and small delay polling through `udelay()`.

## Integration Points
It is selected by `BCM_KONA_WDT` and built as `bcm_kona_wdt.o`; `BCM_KONA_WDT_DEBUG` adds `/sys/kernel/debug/bcm_kona_wdt/info`. The OF compatible is `"brcm,kona-wdt"`.

## Risks
`secure_register_read()` can return `-ETIMEDOUT`, but `get_timeleft()` returns an unsigned value, so error propagation is awkward. The static watchdog device limits the driver to one instance. Resolution controls both maximum timeout and time conversion; changing it requires updating limits consistently. Polling the load flag too long indicates hardware synchronization trouble.

## Test/Build Signals
Build signals include `CONFIG_BCM_KONA_WDT` selecting `WATCHDOG_CORE` and optional debugfs compilation. Runtime signals include successful resolution programming, timeout register writes using `SECS_TO_TICKS()`, stop-on-reboot/unregister behavior, time-left readings converted through resolution, and debugfs info showing control/current values when enabled.
