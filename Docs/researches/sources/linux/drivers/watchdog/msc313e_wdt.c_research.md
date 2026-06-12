# Research: sources/linux/drivers/watchdog/msc313e_wdt.c

## Purpose
This file implements the watchdog-core driver for the MStar MSC313e watchdog block. It exposes a memory-mapped watchdog with a clock-derived period register, supports start, stop, ping, timeout changes, bootloader-running detection, and simple system sleep handling.

## Important APIs/data structures
`struct msc313e_wdt_priv` stores the MMIO base, input clock, and embedded `struct watchdog_device`. The driver registers `msc313e_wdt_ops` with `.start`, `.stop`, `.ping`, and `.set_timeout`, plus `msc313e_wdt_ident` advertising magic close, keepalive, and set-timeout support. The `timeout` module parameter feeds `watchdog_init_timeout()`.

## Control flow
Probe allocates private state, maps the single register resource, gets the clock, fills the watchdog limits, detects a nonzero period as `WDOG_HW_RUNNING`, initializes timeout policy, and registers with `devm_watchdog_register_device()`. Start enables the clock, converts seconds to clock ticks, writes the low/high period registers, and clears the watchdog. Ping writes the clear register. Stop zeros the period and clear registers and disables the clock. Suspend and resume stop or restart only if the watchdog is active.

## Dependencies
The driver depends on platform-device probing, OF compatible `mstar,msc313e-wdt`, devm MMIO mapping, Linux clock APIs, and watchdog core helpers. Timeout range depends directly on `clk_get_rate()`.

## Integration points
It binds through device tree as `msc313e-wdt` and registers a standard watchdog device for userspace. `watchdog_stop_on_reboot()` and `watchdog_stop_on_unregister()` integrate it with reboot and driver teardown paths. PM callbacks preserve active watchdog state across sleep.

## Risks
`set_timeout()` calls `start()`, so changing timeout on a stopped watchdog enables hardware. A zero or unexpected clock rate would make max-timeout calculation unsafe in principle, though probe assumes a valid clock. The period calculation multiplies seconds by clock rate into `u32`, so the advertised max timeout must stay consistent with the hardware register width.

## Test/build signals
Build signals are missing clock, platform, OF, or watchdog-core symbols. Runtime signals include successful probe with mapped registers and clock, watchdog registration, preservation of bootloader-running state through `WDOG_HW_RUNNING`, correct `/dev/watchdog` keepalive behavior, and no suspend/resume clock imbalance.
