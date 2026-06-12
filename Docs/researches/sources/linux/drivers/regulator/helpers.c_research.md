# Research: sources/linux/drivers/regulator/helpers.c

## Purpose
This file provides reusable regulator-framework helper callbacks for drivers whose hardware access is described by `struct regulator_desc` fields. It covers regmap-backed enable/disable/status, voltage selector mapping/listing, pickable voltage ranges, bypass/soft-start/pull-down/active-discharge bits, current-limit selectors, bulk supply-name initialization, regulator identity checks, and ramp-delay selector mapping.

## Important APIs/Data Structures
Important exported APIs include `regulator_is_enabled_regmap()`, `regulator_enable_regmap()`, `regulator_disable_regmap()`, `regulator_get_voltage_sel_regmap()`, `regulator_set_voltage_sel_regmap()`, voltage map/list helpers, current-limit helpers, and `regulator_set_ramp_delay_regmap()`. They depend heavily on `struct regulator_dev`, `struct regulator_desc`, `struct linear_range`, descriptor masks/registers, `volt_table`, `curr_table`, and `ramp_delay_table`.

## Control Flow
The helpers generally read a descriptor register through `rdev->regmap`, mask and shift the field with `ffs(mask) - 1`, then return a selector/value or update the masked register bits. Mapping helpers search tables/ranges for the first selector satisfying requested bounds. Pickable-range setters split a global selector into range plus in-range selector and optionally toggle `apply_bit`.

## Dependencies
The file uses `regmap`, linear-range helpers, regulator driver/consumer headers, bit operations, exported symbols, and `internal.h` for access to the internal `struct regulator` in `regulator_is_equal()`.

## Integration Points
Most PMIC regulator drivers wire these helpers directly into `struct regulator_ops`. Correct descriptor population is the contract: missing masks, unshifted tables, incorrect range selectors, or absent `apply_reg` fields propagate directly into hardware behavior.

## Risks
Several helpers call `BUG_ON()` for invalid descriptor setup, so malformed descriptors can crash rather than fail softly. Current-limit selection chooses the closest allowed value within bounds based on table ordering. Pickable ranges assume contiguous selector accounting and require correct range selector bitfields.

## Test/Build Signals
Build coverage comes from any regulator driver that references the exported helpers. Runtime signals are successful regulator registration and expected reads/writes through regmap; key tests should exercise inverted enable bits, non-zero enable values, apply bits, range boundaries, current-limit bounds, and ramp-delay fallback warnings.
