# Research: sources/linux/drivers/power/supply/samsung-sdi-battery.c

## Purpose
`samsung-sdi-battery.c` is not a live hardware driver; it is a Samsung SDI battery characteristics database. It provides model-specific `power_supply_battery_info` structures, OCV/capacity tables, internal-resistance tables, thermistor resistance tables, and maintenance-charge profiles for other drivers.

## Important APIs and Data Structures
- `struct samsung_sdi_battery` binds a compatible string, human-readable model name, and `struct power_supply_battery_info`.
- Large static tables provide voltage-to-resistance data for charging/discharging, temperature-to-resistance data, OCV-to-capacity data, and maintenance charge phases.
- `samsung_sdi_batteries[]` covers models such as `EB-L1M7FLU`, `EB425161LA`, `EB425161LU`, `EB485159LU`, `EB535151VU`, and `EB585157LU`.
- `samsung_sdi_battery_get_info()` is the exported lookup API.

## Control Flow
- A caller passes a compatible string to `samsung_sdi_battery_get_info()`.
- The function linearly scans `samsung_sdi_batteries[]`, returns `-ENODEV` on no match, otherwise returns a pointer to the embedded battery info and logs the selected model/capacity.
- No dynamic allocation or runtime registration occurs in this file.

## Dependencies
- Depends on power_supply battery-info structures and the local header declaration.
- Exported with `EXPORT_SYMBOL_GPL`, so consumers must be GPL-compatible kernel code.

## Integration Points
- Charger/fuel-gauge drivers can call the exported function when `power_supply_get_battery_info()` needs Samsung SDI model data.
- Compatible strings in this table form the contract with board/device-tree battery descriptions.
- Tables feed generic helpers such as OCV-to-capacity and temperature-to-resistance conversion in other drivers.

## Risks
- The returned `power_supply_battery_info` pointer references static shared data; consumers must treat it as read-only.
- Some comments mark incomplete or questionable calibration data, including minimum voltage and vendor table choices.
- The lookup is exact-string based, so aliases or typoed compatible names silently fail with `-ENODEV`.

## Test/Build Signals
- Build coverage requires `CONFIG_BATTERY_SAMSUNG_SDI` and successful export resolution.
- Functional checks should call `samsung_sdi_battery_get_info()` for each known compatible and an unknown compatible, then validate key fields and table sizes.
