# Research: sources/linux/drivers/acpi/arm64/gtdt.c

## Purpose
This file provides arm64 parsing and runtime helpers for the ACPI GTDT table. It supports arch timer PPI mapping, timer state queries, and discovery of platform timers such as SBSA watchdogs and GT block MMIO timers.

## Important APIs/data structures
- `struct acpi_gtdt_descriptor` caches the active GTDT mapping and platform-timer traversal bounds.
- Public helpers are `acpi_gtdt_map_ppi()`, `acpi_gtdt_c3stop()`, and `acpi_gtdt_init()`.
- `gtdt_parse_timer_block()` converts GT block timer data into `struct arch_timer_mem`.
- `gtdt_import_sbsa_gwdt()` creates `sbsa-gwdt` platform devices.

## Control flow
- `acpi_gtdt_init()` validates table revision and platform timer count, initializes descriptor bounds, and counts valid platform timer substructures.
- `acpi_gtdt_map_ppi()` and `acpi_gtdt_c3stop()` read directly from the cached GTDT descriptor to expose arch timer interrupt and always-on state information.
- `gtdt_platform_timer_init()` reacquires a permanent GTDT mapping, reinitializes the descriptor, walks each platform timer structure, and either imports non-secure watchdogs or registers MMIO timer platform devices.
- Timer-block parsing validates frame counts, maps GSIs, and rolls back IRQ registrations if any frame entry is inconsistent.

## Dependencies
- Depends on ACPI GTDT structures, GSI registration, platform devices, and arch timer definitions.

## Integration points
- Used both during early arch timer initialization and later device init for watchdog/MMIO timer enumeration.
- Produces platform devices consumed by existing `sbsa-gwdt` and `gtdt-arm-mmio-timer` drivers.

## Risks
- The GTDT descriptor must be reinitialized after permanent ACPI mappings become available; stale early mappings would otherwise break parsing.
- Malformed frame counts, duplicate frame numbers, or unmap failures can disable individual timers while allowing others to continue.
- Secure timers are intentionally ignored.

## Test/build signals
- `device_initcall(gtdt_platform_timer_init)` drives runtime enumeration.
- Useful signals include logs for found watchdog/MMIO timer counts and warnings for bad revisions, impossible frame counts, or failed GSI mappings.
