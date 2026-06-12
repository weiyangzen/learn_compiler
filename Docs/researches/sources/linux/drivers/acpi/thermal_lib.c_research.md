# Research: sources/linux/drivers/acpi/thermal_lib.c

## Purpose
Provides reusable helpers for reading ACPI thermal trip-point methods and converting them into either raw ACPI deci-Kelvin values or Linux thermal-framework millicelsius values.

## Important APIs/data structures
- Internal helper `acpi_trip_temp()`: evaluates a named ACPI method and range-checks the returned temperature.
- Raw ACPI-value exports in namespace `ACPI_THERMAL`:
  - `acpi_active_trip_temp()`
  - `acpi_passive_trip_temp()`
  - `acpi_hot_trip_temp()`
  - `acpi_critical_trip_temp()`
- Thermal-framework-facing exports:
  - `thermal_acpi_active_trip_temp()`
  - `thermal_acpi_passive_trip_temp()`
  - `thermal_acpi_hot_trip_temp()`
  - `thermal_acpi_critical_trip_temp()`
- Validation constants:
  - `TEMP_MIN_DECIK`
  - `TEMP_MAX_DECIK`

## Control flow
- `acpi_trip_temp()` evaluates an ACPI method like `_PSV`, `_HOT`, `_CRT`, or `_ACx`.
- If evaluation fails, it returns `-ENODATA`.
- If the returned deci-Kelvin value is outside the accepted firmware sanity range, it stores `THERMAL_TEMP_INVALID` but still returns success.
- The `thermal_acpi_*` wrappers call the raw helpers and convert valid deci-Kelvin readings into millicelsius through `thermal_temp()`.

## Dependencies
- ACPICA integer evaluation via `acpi_evaluate_integer()`.
- Linux thermal constants/conversion helpers such as `THERMAL_TEMP_INVALID` and `deci_kelvin_to_millicelsius()`.
- `struct acpi_device` handles produced by the ACPI scan core.

## Integration points
- Used by `thermal.c` for trip evaluation.
- Exported so other ACPI-aware thermal code can read firmware trip points either in raw ACPI units or thermal-core units.
- The namespace-qualified exports allow tighter module symbol organization around ACPI thermal helpers.

## Risks
- The temperature sanity bounds are heuristic but sensible; firmware values outside them are treated as bogus without a hard failure.
- Active-trip helper only supports IDs `0..9`, matching ACPI naming, so callers must validate index ranges.
- Returning success with `THERMAL_TEMP_INVALID` means callers must check the output value, not just the return code.

## Test/build signals
- Build signals:
  - small helper library with multiple exported symbols.
  - imported by the ACPI thermal driver namespace.
- Runtime signals:
  - debug logs when a trip method evaluation fails or returns an out-of-range value.
