# Research: sources/linux/drivers/watchdog/sl28cpld_wdt.c

## Purpose
This driver controls the watchdog block inside the Kontron SL28 CPLD. It uses the parent device regmap and an offset from firmware properties to arm, disarm, kick, time, and optionally lock the CPLD watchdog.

## Important APIs/data structures
`struct sl28cpld_wdt` combines `struct watchdog_device`, parent `regmap`, register offset, and the `assert_wdt_timeout` mode flag. The watchdog callbacks are `sl28cpld_wdt_start()`, `sl28cpld_wdt_stop()`, `sl28cpld_wdt_ping()`, `sl28cpld_wdt_set_timeout()`, and `sl28cpld_wdt_get_timeleft()`.

## Control flow
Probe requires a parent device and parent regmap, reads the `reg` offset and optional `kontron,assert-wdt-timeout-pin` property, initializes timeout bounds, reads current control and timeout registers, applies a default if hardware timeout is zero, initializes firmware/module timeout, writes it back, and sets nowayout if the hardware lock bit is already set. If hardware is running, it restarts with the selected mode and marks `WDOG_HW_RUNNING` before devm registration.

## Dependencies
The file depends on platform devices, generic device properties, regmap, OF match metadata, and watchdog core helpers. It assumes the parent MFD supplies the actual register map.

## Integration points
The platform driver matches `kontron,sl28cpld-wdt`. It integrates with watchdog core via `devm_watchdog_register_device()` and `watchdog_stop_on_reboot()`. Its `reg` property provides the offset into the parent regmap, not a memory resource mapped by this driver.

## Risks
The hardware lock bit can force `nowayout` globally for the module, which matters if multiple instances were ever attempted. Register writes are only one byte apart, so an incorrect offset can affect neighboring CPLD functions. A zero timeout is treated as invalid hardware/bootloader state and overwritten.

## Test/build signals
Build should validate regmap and property APIs. Runtime tests should cover locked and unlocked hardware, already-running state, optional timeout-pin assertion, timeout property override, ping, stop failure when locked by hardware, and timeleft reads.
