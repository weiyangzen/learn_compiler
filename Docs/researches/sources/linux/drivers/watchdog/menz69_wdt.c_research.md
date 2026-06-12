# Research: sources/linux/drivers/watchdog/menz69_wdt.c

## Purpose
Watchdog driver for the MEN z069 MCB IP core. It controls 16-bit watchdog registers through the MCB bus and watchdog core.

## Important APIs/data structures
- `struct men_z069_drv` stores watchdog_device and mapped MCB base.
- Registers `MEN_Z069_WTR` and `MEN_Z069_WVR` hold enable/timeout and watchdog verification/reset behavior.
- `men_z069_ops` implements start, stop, ping, and set_timeout.

## Control flow
Probe maps the MCB resource, initializes watchdog limits based on 500 Hz timer and 15-bit counter, applies default timeout and nowayout, and registers. Set-timeout converts seconds to timer ticks and writes the timeout field. Start sets the enable bit in WTR. Stop clears it. Ping writes the verification register to reload/trigger the watchdog service path. Remove unregisters the watchdog.

## Dependencies
Depends on the MCB bus, MCB ID matching, resource mapping, watchdog core, and namespace import for MCB APIs.

## Integration points
Binds to MCB device ID for `16z069` and uses `module_mcb_driver`. Userspace interacts through watchdog core.

## Risks
Timeout conversion is limited by a 15-bit counter at 500 Hz. MCB resource mapping and endianness/register width must match the IP core. Stop may be disallowed by nowayout policy.

## Test/build signals
Build with MCB bus and watchdog support. Runtime tests should include MCB probe, timeout register values, start/stop enable bit changes, ping behavior, and unregister cleanup.
