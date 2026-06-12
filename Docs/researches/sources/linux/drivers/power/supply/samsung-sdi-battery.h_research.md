# Research: sources/linux/drivers/power/supply/samsung-sdi-battery.h

## Purpose
`samsung-sdi-battery.h` declares the Samsung SDI battery-info lookup function for consumers and provides a disabled-configuration stub when the backing database is not built.

## Important APIs and Data Structures
- Declares `samsung_sdi_battery_get_info(struct device *dev, const char *compatible, struct power_supply_battery_info **info)`.
- When `CONFIG_BATTERY_SAMSUNG_SDI` is disabled, an inline stub returns `-ENODEV`.
- The API hands back a `struct power_supply_battery_info *` supplied by the implementation file.

## Control Flow
- Callers include the header and call the function unconditionally.
- Kconfig controls whether the call links to the exported implementation or resolves to the inline `-ENODEV` stub.

## Dependencies
- Depends on `struct device` and `struct power_supply_battery_info` declarations from included kernel headers in callers.
- Uses `IS_ENABLED(CONFIG_BATTERY_SAMSUNG_SDI)`.

## Integration Points
- Provides compile-time decoupling for drivers that can optionally use Samsung SDI battery data.
- The `compatible` parameter must match strings in `samsung-sdi-battery.c`.

## Risks
- The header does not include the declarations for `struct device` or `struct power_supply_battery_info`; callers must already include appropriate headers.
- A disabled Kconfig path is indistinguishable from an unknown battery compatible because both return `-ENODEV`.

## Test/Build Signals
- Build with `CONFIG_BATTERY_SAMSUNG_SDI=y/m` should resolve the exported function.
- Build with the config disabled should compile callers through the inline stub and exercise fallback paths.
