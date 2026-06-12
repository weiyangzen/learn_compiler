# Research: sources/linux/include/acpi/acpi_lpat.h

## Purpose
`acpi_lpat.h` declares helpers for LPAT conversion tables, which translate between raw firmware sensor values and temperatures. It gives thermal and sensor code a small ACPI-backed conversion API with no-op stubs when ACPI is disabled.

## Important APIs/data structures
`struct acpi_lpat` stores one raw/temperature pair. `struct acpi_lpat_conversion_table` owns an array of `struct acpi_lpat` entries and a count. Public helpers are `acpi_lpat_raw_to_temp()`, `acpi_lpat_temp_to_raw()`, `acpi_lpat_get_conversion_table()`, and `acpi_lpat_free_conversion_table()`.

## Control flow
With `CONFIG_ACPI`, callers fetch a conversion table for an `acpi_handle`, convert raw readings to temperatures or requested temperatures to raw values, and free the table. Without `CONFIG_ACPI`, conversions return zero, table lookup returns `NULL`, and free is a no-op.

## Dependencies
The header depends on `acpi_handle` and the `CONFIG_ACPI` build symbol. Implementations outside this header are responsible for evaluating the relevant ACPI data and allocating the conversion table.

## Integration points
Thermal-zone, sensor, and platform drivers can use this API when firmware exposes LPAT data. It integrates ACPI method/table-derived calibration data with Linux thermal units without exposing the LPAT parsing details to every caller.

## Risks
The disabled-ACPI stubs return zero, which can look like a valid temperature or raw value if callers fail to check whether a table was available. Interpolation/extrapolation behavior is implementation-defined outside this header, so users should not assume linear behavior beyond documented table semantics.

## Test/build signals
Compile with `CONFIG_ACPI` enabled and disabled to validate both real prototypes and stubs. Runtime tests should use a known LPAT table to verify raw-to-temp and temp-to-raw conversion, boundary handling, and correct freeing.
