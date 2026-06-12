# Research: sources/linux/tools/perf/util/pmu.h

## Purpose
`pmu.h` defines perf's PMU abstraction and declares the API for configuring, querying, enumerating, and destroying individual PMUs.

## Important APIs/Data Structures
- `enum pmu_kind` and PMU type ranges distinguish kernel perf-event PMUs, DRM, HWMON, tool, and fake PMUs.
- `struct perf_pmu` stores names, type, core/uncore flags, cpumaps, format lists, aliases, capabilities, config masks, missing feature flags, and memory-event metadata.
- `struct perf_pmu_info` carries alias-derived scale/unit/per-package/snapshot details.
- `struct pmu_event_info` is the callback payload for event enumeration.
- `struct perf_pmu_format` describes one sysfs format file and its bit mapping.

## Control Flow
Callers use lookup/scanning APIs from `pmus.h` to obtain `struct perf_pmu` instances, then this header's APIs to configure attrs, resolve aliases, enumerate events or formats, open PMU files, parse caps, and free a PMU. The inline `perf_pmu__kind()` classifies a PMU based on its type range.

## Dependencies
- Linux bitmap, perf-event, list, and type headers.
- Perf parse-events terms, generated pmu-events tables, memory-event definitions, and map-symbol support.
- Forward declarations keep some dependencies abstract for callbacks and CPU maps.

## Integration Points
- Shared by PMU implementation, PMU registry, event parser, event printer, attr printer, libpfm bridge, and tests.
- Encodes the contract between sysfs-derived format metadata and `perf_event_attr` packing.

## Risks
- Because `struct perf_pmu` is large and public, field layout changes ripple through many util modules.
- Type ranges reserve high values for tool PMUs; collisions with future kernel PMU types would be problematic.
- Callers must respect ownership of strings, maps, aliases, and caps allocated by `pmu.c`.

## Test/Build Signals
- Header build coverage comes from most perf util objects.
- Tests should validate `perf_pmu__kind()` boundaries, format callbacks, event callbacks, and cleanup paths.
- API compatibility is signaled by successful builds of parse-events, PMU listing, and tool PMU code.
