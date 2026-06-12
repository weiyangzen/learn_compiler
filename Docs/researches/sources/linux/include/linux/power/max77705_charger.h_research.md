# Research: sources/linux/include/linux/power/max77705_charger.h

## Purpose
Defines register bit fields, masks, limits, and runtime data for the Maxim MAX77705 charger driver.

## Important APIs/data structures
Macros describe interrupt bits, status masks, detail fields, mode bits, watchdog/protection values, current limits, and conversion steps. `enum max77705_field_idx` indexes named regmap fields. `max77705_reg_field[]` maps each field index to charger configuration register bit ranges. `struct max77705_charger_data` stores device, regmap, regmap fields, battery info, workqueue, CHGIN work, and charger power-supply pointer.

## Control flow
The driver allocates regmap fields from the static field table, handles charger interrupts/status bits, schedules CHGIN/AICL-related work, and exposes charger state through the power-supply class.

## Dependencies
Includes `linux/regmap.h` and relies on register constants from MAX77705 MFD headers included by implementation files. It also references power-supply and workqueue types.

## Integration points
Used by MAX77705 charger implementation, regmap field access, MFD parent device, battery info parsing, and power-supply reporting.

## Risks
Register-field indexes must stay aligned with `max77705_reg_field[]`; missing entries or wrong masks change hardware behavior. Current-limit units are microamps and must be converted carefully.

## Test/build signals
Build the MAX77705 charger/MFD stack. Runtime signals include regmap field allocation success, interrupt decoding, AICL work execution, and correct current/voltage configuration.
