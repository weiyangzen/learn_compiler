# Research: sources/linux/drivers/acpi/acpi_lpat.c

## Purpose
This file provides reusable helpers for parsing and applying ACPI LPAT temperature conversion tables.

## Important APIs/Data Structures
The central type is `struct acpi_lpat_conversion_table`, which owns an array of `struct acpi_lpat` pairs and a count. Exported APIs are `acpi_lpat_raw_to_temp()`, `acpi_lpat_temp_to_raw()`, `acpi_lpat_get_conversion_table()`, and `acpi_lpat_free_conversion_table()`.

## Control Flow
The conversion helpers perform linear interpolation across adjacent LPAT entries after locating the segment containing the input raw value or temperature. `acpi_lpat_get_conversion_table()` evaluates the device's `LPAT` object, validates that it is an even-length integer package with at least two `(temp, raw)` pairs, copies package integers into newly allocated storage, wraps them in a conversion-table object, and returns it. `acpi_lpat_free_conversion_table()` releases both layers of allocation.

## Dependencies
The file depends on ACPI object evaluation and the public LPAT header in `acpi/acpi_lpat.h`.

## Integration Points
Thermal or sensor drivers can call `acpi_lpat_get_conversion_table()` on their device handle and use the returned helpers to convert firmware raw units to temperatures and back.

## Risks
Interpolation assumes monotonic adjacency but only partly validates ordering; mixed or malformed tables can produce surprising results. The function casts ACPI integers into signed `int`, so extreme firmware values could truncate. Consumers must free the conversion table explicitly.

## Test/Build Signals
This object is built into core ACPI via `acpi-y += acpi_lpat.o`. Runtime validation should cover missing `LPAT`, malformed package contents, both conversion directions, and out-of-range inputs returning `-ENOENT`.
