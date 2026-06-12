# Research: sources/linux/drivers/watchdog/mt7621_wdt.c

## Purpose
This file provides a watchdog-core driver for the Ralink/MediaTek MT7621 and MT7628 timer-based watchdog. It programs timer1 as a millisecond-prescaled watchdog, reports watchdog reset cause from the system controller, and normalizes bootloader-enabled watchdog state.

## Important APIs/data structures
`struct mt7621_wdt_data` holds the timer MMIO base, optional reset control, syscon regmap, and embedded `watchdog_device`. `mt7621_wdt_ops` supplies start, stop, ping, and set-timeout operations. `mt7621_wdt_info` advertises set-timeout, keepalive, and magic-close support. The `nowayout` module parameter is passed to watchdog core.

## Control flow
Probe resolves the syscon by phandle or compatible fallback, maps the timer registers, optionally deasserts a reset line, fills watchdog bounds, reads boot status, initializes timeout to the hardware maximum, and registers the device. If the timer is already enabled, probe stops it, reprograms the driver prescaler and timeout, restarts it, and marks `WDOG_HW_RUNNING`. Start writes the 1 ms prescaler, loads timeout in milliseconds, reloads the timer, and sets enable. Stop reloads first, then clears enable. Shutdown always stops the watchdog.

## Dependencies
The file depends on platform resources, OF, MFD syscon lookup, regmap, reset-controller APIs, MMIO accessors, module parameters, and watchdog core.

## Integration points
The `mediatek,sysctl` phandle or `mediatek,mt7621-sysc` compatible supplies reset-cause bits. The OF compatible is `mediatek,mt7621-wdt`. The optional reset control lets the platform release the watchdog block from reset before programming.

## Risks
The hardware load value is `timeout * 1000` with a maximum derived from `0xffff / 1000`, so incorrect prescaler assumptions would shorten the real timeout. Probe rewrites an already-running watchdog; this is deliberate but has reset risk if register writes are delayed. Shutdown unconditionally stops the watchdog, which may conflict with deployments that expect watchdog coverage during reboot.

## Test/build signals
Build coverage should catch missing syscon/regmap/reset dependencies. Runtime signals include successful syscon resolution, correct `bootstatus` after watchdog reset, visible timer enable bit transitions, and stable behavior when firmware leaves the watchdog running before Linux probes.
