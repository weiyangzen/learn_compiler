# Research: sources/linux/drivers/iommu/iommu-traces.c

## Purpose
This file instantiates and exports IOMMU tracepoints. It is intentionally small: defining `CREATE_TRACE_POINTS` before including `<trace/events/iommu.h>` causes the tracepoint storage and metadata to be emitted in this translation unit.

## Important APIs and Data Structures
- `CREATE_TRACE_POINTS`: enables tracepoint definition instead of only declarations.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(add_device_to_group)`.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(remove_device_from_group)`.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(attach_device_to_domain)`.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(map)` and `EXPORT_TRACEPOINT_SYMBOL_GPL(unmap)`.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(io_page_fault)`.

## Control Flow
There is no runtime control flow beyond module/object initialization performed by tracepoint infrastructure. The exported tracepoints are called by core IOMMU paths such as group add/remove, domain attach, map/unmap, and fault reporting.

## Dependencies
The file depends on generic type and string headers and, most importantly, `<trace/events/iommu.h>`, which defines the tracepoint event classes and call sites. It must be compiled exactly once with `CREATE_TRACE_POINTS` for the IOMMU trace events.

## Integration Points
The tracepoints are used from `iommu.c` through calls such as `trace_add_device_to_group()`, `trace_remove_device_from_group()`, `trace_attach_device_to_domain()`, `trace_map()`, `trace_unmap()`, and `trace_io_page_fault()`. Exporting them allows GPL modules and IOMMU drivers to attach or reference these tracing symbols.

## Risks
The file is a single-definition anchor; duplicating `CREATE_TRACE_POINTS` elsewhere for the same header would cause duplicate symbol problems. Removing an export can break out-of-tree or modular users that depend on the GPL tracepoint symbols.

## Test and Build Signals
Build success confirms the trace header is included in definition mode once. Runtime signals are visible through ftrace/perf trace event availability under IOMMU event names and through events emitted during device grouping, mapping, unmapping, and page fault handling.
