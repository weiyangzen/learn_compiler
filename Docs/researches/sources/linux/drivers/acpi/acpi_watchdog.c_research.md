# Research: sources/linux/drivers/acpi/acpi_watchdog.c

## Purpose
This file parses the ACPI WDAT table and decides whether the platform should expose an ACPI-backed watchdog device. Its job is intentionally narrow: discover usable watchdog resources early and register a `wdat_wdt` platform device when firmware describes one safely.

## Important APIs/Data Structures
- `acpi_watchdog_get_wdat()` fetches and filters the `ACPI_SIG_WDAT` table.
- `acpi_has_watchdog()` is the exported feature probe used elsewhere in the kernel.
- `acpi_watchdog_init()` converts WDAT register descriptors into Linux resources and registers the platform device.
- The important firmware structures are `struct acpi_table_wdat`, `struct acpi_wdat_entry`, and `struct acpi_generic_address`.

## Control Flow
Boot-time flow starts with an optional `acpi_no_watchdog` command-line override. `acpi_watchdog_get_wdat()` returns `NULL` when ACPI is disabled, the override is set, the table is absent, or the table touches RTC SRAM. `acpi_watchdog_init()` then rejects BIOS-disabled watchdogs and legacy PCI-described watchdogs, walks each WDAT entry, converts system-memory or system-IO GAS descriptors into `struct resource`s, merges overlapping entries, and registers a simple platform device.

## Dependencies
The file depends on ACPI table access, Linux resource-list helpers, platform-device registration, and optionally `mc146818rtc` support to detect RTC SRAM conflicts. It also relies on `internal.h` for ACPI-driver-internal declarations.

## Integration Points
The exported `acpi_has_watchdog()` lets other watchdog logic prefer ACPI-described hardware when present. Successful initialization produces a `wdat_wdt` platform device, which is the handoff point to the actual watchdog driver.

## Risks
The main risk is firmware conflict. Some systems route WDAT accesses through RTC SRAM, which collides with the RTC driver, so the file explicitly blackholes those cases. Other risks are malformed GAS descriptors, unsupported address spaces, and incorrect resource merging leading to a partially described watchdog device.

## Test/Build Signals
There are no standalone tests in this file. Build signals come from the exported symbol, the `__setup` boot parameter, and the simple platform-device registration path. Runtime evidence is presence or absence of `wdat_wdt`, plus the info log emitted when RTC-backed WDAT is intentionally skipped.
