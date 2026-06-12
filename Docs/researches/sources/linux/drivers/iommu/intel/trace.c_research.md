# Research: sources/linux/drivers/iommu/intel/trace.c

## Purpose
Instantiates Intel IOMMU tracepoints declared in `trace.h` by defining `CREATE_TRACE_POINTS` in exactly one translation unit.

## Important APIs/Data Structures
No runtime APIs are defined here. The file includes `<linux/string.h>`, `<linux/types.h>`, defines `CREATE_TRACE_POINTS`, then includes `trace.h`.

## Control Flow
Compilation of this file causes the trace event metadata and registration objects for Intel IOMMU tracepoints to be emitted. Runtime behavior is driven by the tracepoint call sites in other Intel IOMMU files.

## Dependencies
Depends entirely on `trace.h` and Linux tracepoint generation machinery.

## Integration Points
Enables tracepoints such as `qi_submit`, `prq_report`, `cache_tag_assign`, `cache_tag_unassign`, and cache-tag flush events to be referenced by Intel IOMMU code and user tracing tools.

## Risks
There must be only one `CREATE_TRACE_POINTS` compilation unit for this trace system. Include-path settings in `trace.h` must match the source tree layout.

## Test/Build Signals
Build signal is successful tracepoint generation. Runtime signal is visibility under ftrace/perf trace event listings for `intel_iommu`.
