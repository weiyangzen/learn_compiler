# Research: sources/linux/tools/perf/util/print-events.c

## Purpose
`print-events.c` orchestrates `perf list` style output for PMU events, raw descriptors, breakpoints, SDT probes, metrics, and optional libpfm events.

## Important APIs/Data Structures
- `print_events()` is the top-level event-listing routine.
- `print_sdt_events()` lists cached SDT events from build-id probe caches.
- `metricgroup__print()` lists metrics grouped through an RB tree of `struct mep`.
- `is_event_supported()` probes whether a perf event attr can be opened.
- `event_type_descriptors[]` maps perf type IDs to display categories.

## Control Flow
`print_events()` delegates to PMU event printing, emits generic raw and breakpoint descriptors, asks PMUs for raw PMU descriptors, lists SDT events, prints metrics, and then adds libpfm events. SDT listing scans build IDs, loads probe caches, de-duplicates names, and adds origin details when names collide. Metric printing groups metrics by semicolon-separated group names, stores them in an RB list, and prints them in sorted order. Event support checks try an open, then retry with `exclude_kernel` and `exclude_guest` fallbacks.

## Dependencies
- PMU registry, PMU event and raw descriptor printing, libpfm hooks, metricgroup tables, build-id cache, probe cache, evsel/thread maps, tracing path, and pager/debug helpers.
- `struct print_callbacks` from `print-events.h` defines the output backend.

## Integration Points
- Central output source for CLI event discovery.
- Reuses PMU, metric, SDT, and libpfm subsystems while keeping display rendering in caller-provided callbacks.
- `is_event_supported()` is used by PMU registry logic to detect extended type support.

## Risks
- Support probing can be affected by permissions and PMU-specific exclude requirements, so list output may differ by user and kernel settings.
- SDT listing depends on build-id cache completeness and probe-cache parseability.
- Metric grouping duplicates group strings and stores other metric strings by reference, so table lifetimes must outlive printing.

## Test/Build Signals
- Runtime signals include `perf list` output containing PMU events, raw descriptors, breakpoint syntax, SDT entries, metrics, and optional libpfm entries.
- Tests should exercise duplicate SDT names, metric multi-group splitting, and event-supported fallback behavior.
- Build requires all listed listing subsystems and optional libpfm stubs or real implementation.
