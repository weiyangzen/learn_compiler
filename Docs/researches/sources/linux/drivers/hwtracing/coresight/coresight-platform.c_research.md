# Research: sources/linux/drivers/hwtracing/coresight/coresight-platform.c

## Purpose
Builds CoreSight platform topology data from firmware descriptions. It parses OF graph bindings and ACPI `_DSD` graph packages, creates output and input connection records, resolves firmware nodes to CoreSight devices, and exposes CPU/static-trace-ID helper APIs.

## Important APIs/data structures
Exports `coresight_add_out_conn()`, `coresight_add_in_conn()`, `coresight_find_csdev_by_fwnode()`, `coresight_get_cpu()`, `coresight_get_static_trace_id()`, and `coresight_get_platform_data()`. It manipulates `struct coresight_platform_data` and `struct coresight_connection`, including `src_port`, `dest_port`, `dest_fwnode`, optional filter-source fields, and dynamically sized connection arrays.

## Control flow
`coresight_get_platform_data()` allocates platform data, dispatches to OF or ACPI parsing based on `dev_fwnode()`, and releases partial data on failure. OF parsing scans output endpoints, skips legacy input endpoints, resolves remote devices, records destination fwnodes, and validates optional `filter-source` references. ACPI parsing validates `_DSD` graph packages, accepts CoreSight graph UUID entries, parses master links into output connections, and ignores slave links except for validation.

## Dependencies
Depends on OF graph APIs, ACPI object parsing, platform and AMBA bus lookup, CoreSight bus lookup, cpumask/CPU-node helpers, device-managed allocation, and `coresight_release_platform_data()` from the CoreSight core.

## Integration points
Every CoreSight component driver in this group calls `coresight_get_platform_data()` during probe before registering its `coresight_device`. The resulting connections drive path building, sysfs link creation, source-to-sink traversal, and optional source filtering.

## Risks
Topology construction is probe-order sensitive; unresolved remote devices return `-EPROBE_DEFER`. Duplicate output ports are rejected. Fwnode reference ownership must be balanced by platform-data release or device removal. ACPI graph validation is strict about package shapes and supports only one CoreSight graph per device.

## Test/build signals
Build coverage comes from CoreSight platform support. Runtime signals include successful probe of OF/ACPI described CoreSight components, absence of duplicate-port warnings, correct `/connections` sysfs links, and correct CPU/static trace ID discovery.
