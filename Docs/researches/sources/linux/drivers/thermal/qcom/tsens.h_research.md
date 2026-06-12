# Research: sources/linux/drivers/thermal/qcom/tsens.h

## Purpose
Defines the shared Qualcomm TSENS driver contract used by the common driver and TSENS version/platform files. It centralizes calibration constants, sensor/private data structures, version and interrupt enums, register-field IDs, feature descriptors, platform-data descriptors, legacy calibration format descriptions, and exported helper prototypes.

## Important APIs/data structures
- Calibration constants: `NO_PT_CALIB`, `ONE_PT_CALIB`, `TWO_PT_CALIB`, no-offset variants, `CAL_DEGC_PT1`, `CAL_DEGC_PT2`, `SLOPE_FACTOR`, and default threshold bounds.
- Versioning and IRQ enums: `enum tsens_ver` and `enum tsens_irq_type`.
- Runtime state: `struct tsens_sensor`, `struct tsens_priv`, and `struct tsens_context`.
- Callback contract: `struct tsens_ops` with init, calibrate, get-temp, enable/disable, suspend, and resume hooks.
- Hardware description: `struct tsens_features`, `struct tsens_plat_data`, and the many `extern struct tsens_plat_data data_*` declarations.
- Register mapping helpers: sensor-wide `REG_FIELD_*` macros and `enum regfield_ids`.
- Legacy nvmem parsing descriptors: `struct tsens_single_value` and `struct tsens_legacy_calibration_format`.

## Control flow
- Platform files instantiate `struct tsens_plat_data` and `struct tsens_features`, then the common probe path in `tsens.c` uses those descriptors to allocate `struct tsens_priv` and register thermal zones.
- SoC-specific ops use the prototypes here to call common nvmem calibration, slope/intercept computation, register initialization, common temperature reads, and common resume handling.
- `enum regfield_ids` provides stable numeric indexes into `priv->rf[]`; `init_common()` allocates field handles in grouped loops based on this ordering.
- `struct tsens_sensor` is embedded as a flexible array in `struct tsens_priv`, so the selected sensor count at probe time determines runtime object size.

## Dependencies
- Linux regmap, interrupt, thermal, and slab headers.
- `tsens.c` implements most declared helper functions.
- Version-specific TSENS files supply platform data declared here.
- Device-tree compatible matching and nvmem layouts are represented indirectly through the platform data and calibration descriptors.

## Integration points
- Shared header included by the common TSENS driver and all TSENS version/SoC support files.
- `struct tsens_ops` is the integration boundary between common lifecycle/thermal registration and SoC-specific register programming.
- `struct tsens_plat_data` connects OF match entries to sensor count, hardware IDs, feature flags, ops, and register-field tables.
- Exported helper prototypes allow version files to reuse common calibration and temperature conversion flows without duplicating them.

## Risks
- The comment above `enum regfield_ids` is a real constraint: changing enum order can break `init_common()` allocation loops and threshold/temperature field indexing.
- The header encodes a maximum of 16 sensors; platform data with larger counts is rejected in the common code.
- Feature flags such as `adc`, `crit_int`, `combo_int`, and `srot_split` must match hardware or register conversions and IRQ handling become wrong.
- Legacy calibration descriptors are low-level bit descriptors; bad indexes or shifts can corrupt slope/offset calculation.

## Test/build signals
- Build failures will appear as missing `data_*` symbols, mismatched ops prototypes, or invalid uses of `MAX_REGFIELDS`.
- Runtime validation is indirect: successful TSENS probe means platform data, fields, feature flags, and callbacks matched the common driver's expectations.
- Debugfs sensor slope/offset output from `tsens.c` is a useful signal that `struct tsens_sensor` fields and calibration helpers from this header are wired correctly.
