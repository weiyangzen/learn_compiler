# Research: sources/linux/drivers/clocksource/timer-tegra186.c

## Purpose
This driver handles the Tegra186/Tegra234 timer block as a platform driver. It exposes three hardware counters as clocksources and builds a watchdog device on top of a preconfigured timer channel.

## Important APIs/Data Structures
- `struct tegra186_timer` owns the MMIO base, SoC descriptor, watchdog instance, and three `struct clocksource` objects (`tsc`, `osc`, `usec`).
- `struct tegra186_tmr` models one timer channel; `struct tegra186_wdt` embeds `struct watchdog_device`.
- `tegra186_wdt_enable()/disable()/ping()/set_timeout()/get_timeleft()` implement watchdog operations.
- `tegra186_timer_tsc_read()` performs a stable 56-bit read by checking the high register before and after reading the low register.

## Control Flow
- `tegra186_timer_probe()` allocates state, ioremaps the resource, verifies IRQ availability, creates watchdog 0, and registers the TSC, OSC, and USEC clocksources in sequence.
- Watchdog creation reads existing `WDTCR` state, detects locked-down configuration, binds the watchdog to the timer source encoded in hardware, initializes timeout bounds, and registers with the watchdog core.
- Suspend/resume disable and re-enable the watchdog only if it is active.
- `tegra186_timer_remove()` unregisters the clocksources; device-managed allocations clean up the rest.

## Dependencies
- Platform driver core, OF match data, watchdog framework, Linux clocksource APIs, MMIO access helpers, PM ops, and `FIELD_GET()` bitfield decoding.
- DT compatibles: `nvidia,tegra186-timer` and `nvidia,tegra234-timer`.

## Integration Points
- Registers as `platform_driver` named `tegra186-timer`.
- Integrates with the watchdog subsystem through `devm_watchdog_register_device()`.
- Makes three clocksources available to generic kernel timekeeping; all are rated 300.

## Risks
- Probe requires `platform_get_irq(pdev, 0)` even though the visible code mainly uses watchdog/timer registers; missing IRQ information blocks the entire driver.
- `tegra186_wdt_create()` trusts the timer source encoded in `WDTCR`; misconfigured firmware could bind the watchdog to an unexpected timer.
- The driver only unregisters clocksources on remove; watchdog and timer channel lifecycle relies on devm ownership being correct.

## Test/Build Signals
- Loadable module-style build path through `module_platform_driver(tegra186_wdt_driver)`.
- PM coverage exists via `SIMPLE_DEV_PM_OPS`.
- Probe emits explicit errors for watchdog creation and each clocksource registration stage, which are the main runtime validation signals.
