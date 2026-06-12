# Research: sources/linux/drivers/watchdog/rn5t618_wdt.c

## Purpose
This watchdog-core driver supports the watchdog in Ricoh RN5T618 PMICs. It programs PMIC watchdog and power interrupt registers through the parent MFD regmap.

## Important APIs/Data Structures
- `struct rn5t618_wdt` embeds `struct watchdog_device` and stores the parent `struct rn5t618 *`.
- `rn5t618_wdt_map[]` maps hardware WDOGTIM encodings to supported timeouts: 1, 8, 32, and 128 seconds.
- `rn5t618_wdt_set_timeout()` selects the first supported hardware timeout whose interrupt-plus-reset window can satisfy the requested timeout.
- Start/stop/ping operate through `regmap_update_bits()`, `regmap_read()`, and `regmap_write()`.

## Control Flow
Probe obtains the parent RN5T618 struct from `dev_get_drvdata(dev->parent)`, initializes watchdog bounds from the map, reads `RN5T618_POFFHIS` for bootstatus, initializes timeout from the module parameter, sets nowayout, and registers with watchdog core. Start programs timeout, enables repower-on, enables the watchdog, and enables the watchdog interrupt. Ping reads and rewrites the watchdog register to restart the counter, then clears the pending watchdog interrupt. Stop clears only the watchdog-enable bit.

## Dependencies
- Parent RN5T618 MFD and its regmap/register definitions.
- Platform alias `platform:rn5t618-wdt`.
- Watchdog core.

## Integration Points
The driver is an MFD child and reports PMIC power-off history through watchdog bootstatus (`WDIOF_POWERUNDER` or `WDIOF_CARDRESET`). It exposes standard watchdog timeout, magic close, and keepalive operations.

## Risks
- Hardware timeout choices are coarse; requested values are rounded up according to the map and stored as the selected supported value.
- Ping depends on read/write access to the watchdog register, not a dedicated kick bit.
- Start has a multi-register sequence; partial failure may leave repower-on enabled but watchdog interrupt disabled or vice versa.
- Bootstatus interpretation depends on `RN5T618_POFFHIS` bits from the parent PMIC.

## Test/Build Signals
Build requires RN5T618 MFD/regmap support and watchdog core. Runtime testing should cover all timeout map entries, invalid timeout rejection, start error unwinding observations, ping interrupt clearing, stop behavior, and bootstatus reporting.
