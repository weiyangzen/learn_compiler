# Research: sources/linux/drivers/watchdog/alim7101_wdt.c

## Purpose
This driver supports the ALi M7101 PMU watchdog, including old Cobalt board behavior. Because the hardware timeout is about one second, it uses a kernel timer to ping hardware frequently while userspace only needs to refresh a longer software heartbeat.

## Important APIs/Data Structures
Key routines are `wdt_timer_ping()`, `wdt_change()`, `wdt_startup()`, `wdt_turnoff()`, `wdt_keepalive()`, the file operations `fop_open()`, `fop_write()`, `fop_ioctl()`, `fop_close()`, and notifier handlers `wdt_notify_sys()` and `wdt_restart_handle()`. Global state includes `timer`, `next_heartbeat`, `alim7101_pmu`, `timeout`, `use_gpio`, `nowayout`, and magic-close flags.

## Control Flow
Module init finds the M7101 PMU, programs the watchdog to one second, validates the companion southbridge revision, optionally requires `use_gpio` for old revisions, registers reboot and restart notifiers, and registers `/dev/watchdog`. Open starts the hardware and kernel ping timer. The timer pings hardware only while `jiffies` is before `next_heartbeat`; userspace writes and keepalive ioctls extend that deadline. Close stops the timer only after magic close. The restart handler enables the watchdog and loops until reset.

## Dependencies
The file depends on PCI config-space access, Linux timers and jiffies, reboot/restart notifier APIs, miscdevice registration, I/O user-copy helpers, and watchdog ioctl constants.

## Integration Points
It is selected by `ALIM7101_WDT` and built as `alim7101_wdt.o`. Userspace integration is the legacy `/dev/watchdog` interface. System restart integration uses a high-priority restart handler because some Cobalt devices rely on the watchdog to reboot.

## Risks
The design intentionally relies on a kernel timer to bridge the short hardware timeout; timer stalls or long interrupt-disabled sections can cause reset. Old revision handling forces `nowayout` when `use_gpio` is required. The restart handler spins forever. Global state restricts the driver to one device.

## Test/Build Signals
Build coverage requires PCI support. Runtime signals include PMU and southbridge detection, timer ping cadence every `HZ/4+1`, `WDIOC_SETTIMEOUT` adjusting the software heartbeat, `use_gpio` toggling GPIO output on old hardware, notifier registration, and clean unregister paths stopping the timer and dropping PCI references.
