# Research: sources/linux/include/linux/acpi.h

## Purpose
This is the broad Linux ACPI integration header. It exposes ACPI companion handling, table parsing, resource and IRQ helpers, device/property APIs, power-management hooks, probe-table macros, and config-gated stubs for non-ACPI builds.

## Important APIs/Data Structures
Important items include ACPI companion macros (`ACPI_COMPANION`, `ACPI_HANDLE`), IRQ model enums, table parse handlers, debugger ops, MADT validation, device/property accessors, scan/probe declarations, PM callbacks, GPIO/IRQ helpers, topology/PPTT helpers, and ACPI table probe macros. Many functions are declared under `CONFIG_ACPI` with inline stubs otherwise.

## Control Flow
Boot code prepares and parses ACPI tables, establishes IRQ/NUMA/resource data, and creates ACPI device companions for physical devices. Drivers then query properties, resources, IRQs, and power state through these APIs. PM paths call ACPI suspend/resume/runtime hooks when enabled and default to benign stubs otherwise.

## Dependencies
It depends on ACPICA headers, firmware table infrastructure, device/fwnode/property APIs, resource types, modules, mutexes, debug infrastructure, architecture ACPI hooks, GPIO, PM, topology, watchdog, and platform-specific config symbols.

## Integration Points
This header is an integration hub for boot, driver core, ACPI scan, PCI/platform devices, IRQ domains, GPIO, IOMMU adjunct headers, suspend/resume, and table-driven driver probing.

## Risks
Because it is widely included, API or stub changes have large build impact. ACPI table parsing must validate lengths. Companion/fwnode ownership and PM hook ordering are subtle. Stubs must preserve caller expectations in non-ACPI builds.

## Test/Build Signals
Signals include allmodconfig-style build coverage, ACPI and non-ACPI builds, boot table parsing, device enumeration, IRQ/resource lookup, property reads, suspend/resume, and ACPI table probe execution.
