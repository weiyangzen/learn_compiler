# Research: sources/linux/drivers/watchdog/bd9576_wdt.c

## Purpose
This file implements a watchdog-core driver for ROHM BD9576MUF and BD9573MUF PMIC watchdog blocks. The hardware is controlled through parent-device GPIO lines for enable and ping, while timeout/window configuration is programmed through the parent regmap.

## Important APIs/data structures
`struct bd9576_wdt_priv` stores the enable GPIO, ping GPIO, parent regmap, device pointer, and embedded `struct watchdog_device`. The watchdog operations are `bd9576_wdt_start`, `bd9576_wdt_stop`, and `bd9576_wdt_ping`. Helper routines `find_closest_fast`, `find_closest_slow_by_fast`, and `find_closest_slow` translate requested hardware margins into BD957x register selector fields.

## Control flow
Probe allocates private data, obtains the parent regmap, resolves `rohm,watchdog-enable` and `rohm,watchdog-ping` GPIOs from the parent fwnode, parses optional `rohm,hw-timeout-ms`, programs the watchdog mode, initializes watchdog core metadata, and registers the device. Start asserts the enable GPIO then pulses the ping GPIO. Stop deasserts enable. Ping toggles the ping GPIO high then low.

## Dependencies
The driver depends on the platform-device model, watchdog core, gpiod consumer API, firmware properties, regmap, and ROHM BD957x MFD register definitions.

## Integration points
It binds as platform driver `bd9576-wdt` and expects to be instantiated by the ROHM MFD parent. The watchdog core receives `min_hw_heartbeat_ms` and `max_hw_heartbeat_ms`, allowing software keepalive behavior around the hardware heartbeat window.

## Risks
Invalid or reversed `rohm,hw-timeout-ms` values can make selector calculation fail. GPIO polarity and fwnode placement are critical because enable and ping are not discovered from the child node. Window mode can reject otherwise plausible margins when no slow selector can pair with the chosen fast selector.

## Test/build signals
Build coverage should include the ROHM MFD headers and watchdog core. Runtime signals are successful `devm_watchdog_register_device`, GPIO acquisition, and absence of selector errors during probe. Exercise start, ping, stop, and reboot stop behavior through `/dev/watchdog`.
