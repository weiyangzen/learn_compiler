# Research: sources/linux/drivers/watchdog/bcm2835_wdt.c

## Purpose
This driver supports the Broadcom BCM2835 watchdog and reset controller block. It also provides a Raspberry Pi-specific power-off path by programming firmware-visible reset-state bits before triggering watchdog reset.

## Important APIs/Data Structures
`struct bcm2835_wdt` stores the PM register base and a spinlock. The watchdog operations are `bcm2835_wdt_start()`, `bcm2835_wdt_stop()`, `bcm2835_wdt_get_timeleft()`, and `bcm2835_restart()`. `bcm2835_power_off()` and `__bcm2835_restart()` provide reset/poweroff integration. `bcm2835_wdt_wdd` is the static watchdog device.

## Control Flow
Probe obtains the parent `struct bcm2835_pm`, allocates driver state, points at the parent PM base, initializes timeout and nowayout, detects already-running hardware from reset-control bits, sets restart priority, registers the watchdog, and optionally installs `pm_power_off` when the parent node is the system power controller. Start writes the watchdog timeout and full-reset mode under a spinlock. Stop writes reset-control reset bits. Restart programs a very short timeout and full reset. Power-off marks the halt partition in `PM_RSTS` and uses the same restart path.

## Dependencies
The file depends on the BCM2835 PM MFD parent, platform devices, MMIO access, watchdog core, spinlocks, OF system-power-controller detection, and the global `pm_power_off` hook.

## Integration Points
It is selected by `BCM2835_WDT` and built as `bcm2835_wdt.o`. It uses platform alias `"bcm2835-wdt"` and integrates with kernel restart and optional poweroff, while userspace uses the watchdog core device.

## Risks
The static watchdog device and global poweroff pointer limit the driver to one active instance. Register writes require `PM_PASSWORD`. Timeout conversion uses the firmware watchdog tick format. The power-off behavior is Raspberry Pi firmware-specific and uses reset rather than true hardware power removal.

## Test/Build Signals
Build signals include `CONFIG_BCM2835_WDT` selecting `WATCHDOG_CORE`. Runtime signals include parent PM data availability, `WDOG_HW_RUNNING` detection when firmware left reset mode active, `max_hw_heartbeat_ms` matching the 20-bit watchdog field, restart priority 128 registration, and `pm_power_off` installation only when no handler already exists.
