# Research: sources/linux/drivers/watchdog/nic7018_wdt.c

## Purpose
This file implements an ACPI/platform watchdog-core driver for National Instruments NIC7018 hardware. It programs an I/O-port watchdog using a small set of divider/counter presets and exposes approximate set-timeout and get-timeleft support.

## Important APIs/data structures
`struct nic7018_wdt` stores the I/O base, selected period, and embedded watchdog device. `struct nic7018_config` maps a period to a divider value. `nic7018_wdd_ops` supplies start, stop, ping, set-timeout, and get-timeleft. `nic7018_get_config()` chooses a hardware counter and divider for a requested timeout.

## Control flow
Probe reserves an I/O resource, fills watchdog metadata, initializes timeout and nowayout, unlocks the watchdog registers, registers the watchdog, and leaves registers unlocked until remove. Set-timeout chooses a 2-second or 32-second period mode, writes counter/divider to the preset register, and updates `wdd->timeout` to the actual rounded hardware value. Start programs timeout, enables the reload port, reloads once, and enables reset. Ping writes to the reload port. Stop clears control, reload control, and preset bits. Time-left reads the current count nibble and converts it using the stored period.

## Dependencies
The driver depends on ACPI match ID `NIC7018`, platform I/O resources, `inb()`/`outb()`, devm I/O region reservation, and watchdog core.

## Integration points
It binds through a platform driver with an ACPI match table. The watchdog core handles userspace access, while the driver directly manages the hardware lock register with `UNLOCK` during probe and `LOCK` during remove.

## Risks
Requested timeout values are quantized; `set_timeout()` may return success with a different actual timeout. The register unlock spans the driver lifetime, increasing the importance of exclusive I/O region ownership. `get_timeleft()` depends on `wdt->period` having been initialized by a prior timeout programming path.

## Test/build signals
Build signals are ACPI/platform and watchdog-core support. Runtime signals include I/O region reservation, unlock/register/lock behavior, actual timeout rounding visible through `WDIOC_GETTIMEOUT`, reload-port ping success, and nonzero time-left while running.
