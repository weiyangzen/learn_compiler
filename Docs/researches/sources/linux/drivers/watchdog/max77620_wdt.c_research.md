# Research: sources/linux/drivers/watchdog/max77620_wdt.c

## Purpose
Watchdog driver for Maxim MAX77620/MAX77714 PMIC variants. It controls watchdog enable, ping, and timeout fields through the parent PMIC regmap.

## Important APIs/data structures
- `struct max77620_variant` defines variant-specific register, enable bit, timeout mask, and timeout mapping.
- `struct max77620_wdt` stores watchdog_device, regmap, device pointer, and variant data.
- `max77620_wdt_ops` implements start, stop, ping, and set_timeout.
- Timeout values map to PMIC-supported discrete encodings.

## Control flow
Probe gets variant data from platform device ID, obtains the parent regmap, initializes watchdog limits/options, sets nowayout and timeout, and registers the watchdog. Start sets the watchdog enable bit. Stop clears it when allowed. Ping writes the refresh/update bit or sequence through regmap. Set-timeout converts requested seconds to the nearest supported variant field and updates PMIC registers.

## Dependencies
Depends on parent MAX77620/MAX77714 MFD regmap, platform device IDs, watchdog core, and regmap update APIs.

## Integration points
Binds as an MFD child platform driver for `max77620-watchdog` and `max77714-watchdog`. The PMIC parent supplies register access and variant identity.

## Risks
Timeouts are limited to PMIC discrete values and may be rounded. Variant data must match register layout or writes can affect wrong PMIC bits. Stop behavior is constrained by nowayout and PMIC semantics. Parent regmap availability is mandatory.

## Test/build signals
Build with MFD/regmap/watchdog support. Runtime signals include platform ID matching, regmap update success, timeout encoding, ping refresh, and PMIC reset after missed keepalive.
