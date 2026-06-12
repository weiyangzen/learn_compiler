# Research: sources/linux/drivers/iio/industrialio-acpi.c

## Purpose

This file provides ACPI helper functions for IIO drivers. It reads Microsoft-style ACPI rotation matrices into `struct iio_mount_matrix` and provides a backward-compatible helper to retrieve ACPI device instance names plus match data.

## Important APIs/Data Structures

- `iio_read_acpi_mount_matrix()` evaluates an ACPI method such as `ROTM`, validates a 3-string package, parses each row as three integers, and fills `orientation->rotation`.
- `iio_get_acpi_device_name_and_data()` matches the current driver's ACPI table and optionally returns `driver_data`.
- ACPI objects used include `acpi_buffer`, `union acpi_object`, and ACPI package/string elements.
- Both helpers are exported with `EXPORT_SYMBOL_GPL`.

## Control Flow

- Mount-matrix read first checks for an ACPI handle and the requested method, then evaluates it.
- The returned object must be a package of three strings; each string must parse as three integers.
- Values are accepted only if each matrix element is `-1`, `0`, or `1`; accepted entries are stored as canonical string pointers expected by `iio_mount_matrix`.
- The buffer allocated by ACPI is freed before returning success or failure.
- Device-name helper checks for an ACPI handle, matches against the driver's ACPI match table, returns optional driver data, and returns `dev_name(dev)`.

## Dependencies

- ACPI core object evaluation and matching APIs.
- IIO mount-matrix data model.
- Device driver ACPI match tables.
- Kernel formatted parsing through `sscanf()`.

## Integration Points

- Used by IIO sensor drivers that need orientation data from ACPI firmware, including drivers that prefer `ROTM` before generic firmware properties.
- Supports alternate method names such as `ROMK` or `ROMS` for dual-accelerometer systems.
- The name/data helper remains available for older IIO drivers but is explicitly documented as backward compatibility only.

## Risks

- The mount matrix accepts only -1/0/1 orthogonal-style entries; firmware with scaled or non-integer matrices is rejected.
- Parsed string pointers are assigned to static string literals, not copied from ACPI, which is correct for accepted values but relies on the IIO matrix representation expecting strings.
- Error logs are emitted for malformed ACPI data but absence of ACPI or method fails silently by design.
- `iio_get_acpi_device_name_and_data()` dereferences `dev->driver->acpi_match_table`, so callers need a bound driver with a valid table.

## Test/Build Signals

- Build signal: exports `iio_read_acpi_mount_matrix` and `iio_get_acpi_device_name_and_data`.
- Firmware signal: a valid `ROTM` package of three strings like `1 0 0` should populate all nine rotation entries.
- Failure signal: malformed package shape, non-string elements, unparsable rows, or values outside -1/0/1 should return false.
- Integration signal: drivers using ACPI mount matrices should fall back to other orientation sources when this helper returns false.
