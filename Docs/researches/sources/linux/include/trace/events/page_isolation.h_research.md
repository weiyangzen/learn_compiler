# Research: sources/linux/include/trace/events/page_isolation.h

## Purpose
Defines the `page_isolation` trace system for reporting ranges tested by page isolation logic.

## Important APIs/Data Structures
`TRACE_EVENT(test_pages_isolated)` records start and end PFNs and a result value.

## Control Flow
Memory isolation code emits the event after checking whether a PFN range is isolated. The tracepoint snapshots the range and return/result code for later diagnosis.

## Dependencies
Includes `linux/tracepoint.h` and relies on caller-provided PFN values.

## Integration Points
Used by memory hotplug, compaction, or migration-related code paths that need visibility into page isolation range checks.

## Risks
PFN ranges expose physical memory layout. A single result code does not explain the exact page that failed without additional tracing.

## Test/Build Signals
Build validates the simple PFN schema. Runtime validation is enabling `page_isolation:test_pages_isolated` during memory isolation or hotplug tests and observing expected PFN ranges.
