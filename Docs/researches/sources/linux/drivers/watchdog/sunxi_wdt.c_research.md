# Research: sources/linux/drivers/watchdog/sunxi_wdt.c

## Purpose
This driver supports Allwinner sunxi watchdog variants. It maps variant-specific register offsets and key values, programs reset mode, timeout interval, keepalive reload, stop, and restart behavior through the watchdog framework.

## Important APIs/data structures
`struct sunxi_wdt_reg` captures per-SoC offsets, timeout shift, reset mask/value, and optional key value. `struct sunxi_wdt_dev` stores the watchdog device, base, and selected register layout. The timeout map converts supported seconds to register values. Operations include start, stop, ping, set-timeout, and restart.

## Control flow
Probe selects variant data from OF, maps registers, initializes watchdog limits, applies module/DT timeout and nowayout, sets restart priority, stores drvdata, stops hardware to known state, sets stop-on-reboot, and registers with devm. Start programs system-reset function, writes timeout, then enables the watchdog. Restart sets the shortest interval, reloads, and loops re-enabling until reset occurs.

## Dependencies
The file depends on OF match data, platform MMIO resources, watchdog core, delays for restart loop, and standard MMIO accessors.

## Integration points
Compatible strings include `allwinner,sun4i-a10-wdt`, `sun6i-a31-wdt`, `sun20i-d1-wdt`, and `sun55i-a523-wdt`. Restart priority 128 lets watchdog core use it as a system restart handler.

## Risks
Only discrete timeout values are supported; unsupported values are rounded up by one second if the map entry is zero, which can still select zero for some invalid paths if core bounds changed. Restart intentionally never returns. Variant key values must be correct or writes may be ignored by newer hardware.

## Test/build signals
Build should validate all variant tables and OF matching. Runtime tests should cover each compatible, timeout rounding for unsupported values, stop-on-reboot, restart path, key-protected register writes, and initial stop-before-register behavior.
