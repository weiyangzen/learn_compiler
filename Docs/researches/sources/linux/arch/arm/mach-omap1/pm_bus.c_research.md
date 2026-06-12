# Research: sources/linux/arch/arm/mach-omap1/pm_bus.c

## Purpose
Adds runtime PM clock-domain support for OMAP1 platform devices by registering a default PM domain and associating PM clock notifier behavior with the platform bus.

## Important APIs/data structures
- `default_pm_domain`: `struct dev_pm_domain` using `USE_PM_CLK_RUNTIME_OPS` and `USE_PLATFORM_PM_SLEEP_OPS`.
- `platform_bus_notifier`: `struct pm_clk_notifier_block` mapping the default domain to clock IDs `ick` and `fck`.
- `omap1_pm_runtime_init()`: `core_initcall` initializer.

## Control flow
At core-init time, `omap1_pm_runtime_init()` checks `cpu_class_is_omap1()`. On OMAP1 it registers a PM clock notifier for `platform_bus_type`, allowing platform devices to acquire PM-clk handling automatically through the default domain.

## Dependencies
Relies on generic runtime PM, PM clock, platform device, and clk frameworks plus SoC classification from `soc.h`.

## Integration points
Hooks into the global platform bus rather than individual drivers. Devices exposing `ick` and `fck` clocks can participate in generic runtime PM without OMAP1-specific code in each driver.

## Risks
The file assumes the standard OMAP platform clock names `ick` and `fck`. Devices that diverge from those names will not benefit from this helper. Since it is a broad bus-level notifier, mistakes affect many devices at once.

## Test/build signals
Build gating is minimal because the file is tiny. A successful `core_initcall` path depends on OMAP1 CPU detection and PM clock framework availability. There are no explicit logs on success, so runtime verification is indirect through device PM behavior.
