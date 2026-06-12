# Research: sources/linux/drivers/regulator/tps6586x-regulator.c

## Purpose
This file implements the regulator child driver for TI TPS6586x PMIC variants. It registers SYS, SM, and LDO regulators with variant-specific descriptor overrides, optional OF parsing, dual enable-bit preinitialization, and slew-rate setup for SM0/SM1.

## Important APIs and Data Structures
- `struct tps6586x_regulator` wraps a descriptor plus two possible enable register/bit pairs.
- Descriptor macros define table-based LDOs, linear LDOs, DVM regulators with apply bits, fixed LDOs, and the SYS pseudo-regulator.
- Base and variant-specific descriptor arrays are selected by `find_regulator_info()`.
- `tps6586x_regulator_preinit()` normalizes hardware state so the driver controls the preferred enable bit when two enable bits are ORed in hardware.
- `tps6586x_parse_regulator_dt()` maps OF regulator children to regulator IDs and adjusts SYS supply references.

## Control Flow
Probe obtains platform data or parses OF, queries the parent PMIC version, and iterates through all regulator IDs. For each ID it finds the correct descriptor for the chip version, preinitializes enable bits, prepares regulator config with init data and optional OF node, registers the regulator, and applies slew-rate settings if present in init-data driver data.

Runtime operations are mostly generic regulator helpers using descriptor fields. DVM regulators use `apply_reg` and `apply_bit` to commit voltage changes. Read-only or system regulators expose reduced operation sets.

## Dependencies
- Parent TPS6586x MFD for version, regmap-like read/write helpers, and register constants.
- Regulator core and OF regulator matching.
- Platform data or OF regulator child nodes under `regulators`.

## Integration Points
- Platform driver name and alias are `tps6586x-regulator`.
- OF child names include `sys`, `sm0`, `sm1`, `sm2`, `ldo0` through `ldo9`, and `ldo_rtc`.
- Variant overrides cover TPS658623/624, TPS658640/640v2, and TPS658643 differences.

## Risks
- The probe loop attempts every regulator ID up to `TPS6586X_ID_MAX_REGULATOR`; `find_regulator_info()` must cover all IDs for each supported version.
- Static descriptors are reused and mutated only indirectly; variant-specific selection must remain accurate to avoid wrong voltage ranges.
- Dual enable-bit preinit changes live hardware state during probe.
- Slew-rate settings are only valid for SM0 and SM1; invalid board data aborts probe.

## Test and Build Signals
- Build with TPS6586x MFD, OF, and regulator support.
- Probe tests should cover each PMIC version and ensure all expected regulators register.
- Device-tree tests should validate regulator child matching and SYS supply propagation.
- Runtime tests should exercise DVM voltage apply bits and SM0/SM1 slew-rate configuration.
