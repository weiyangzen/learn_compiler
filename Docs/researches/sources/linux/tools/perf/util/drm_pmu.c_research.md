# Research: sources/linux/tools/perf/util/drm_pmu.c

## Purpose
This file implements a synthetic perf PMU for Linux DRM client usage statistics exposed through `/proc/<pid>/fdinfo`. It discovers DRM devices/events, presents them as PMU events, and reads counters by aggregating matching fdinfo lines system-wide or per thread PID.

## Important APIs/data structures
- `struct drm_pmu` embeds `struct perf_pmu` and owns an array of discovered `struct drm_pmu_event`.
- `struct drm_pmu_event` stores event name, description, and unit.
- `perf_pmus__read_drm_pmus()` scans procfs and adds DRM PMUs to the PMU list.
- `drm_pmu__have_event()`, `drm_pmu__for_each_event()`, `drm_pmu__num_events()`, `drm_pmu__config_terms()`, and `drm_pmu__check_alias()` implement PMU event parsing/listing behavior.
- `evsel__drm_pmu_read()` reads and accumulates counter values into perf counts.

## Control flow
Discovery walks procfs, opens each process's `fd` directory, filters character devices with DRM major number 226, avoids duplicate minor devices as requested, opens corresponding `fdinfo` files, and looks for `drm-driver:` plus known `drm-*` statistic prefixes. Each unique driver becomes a synthetic PMU with encoded type in the DRM PMU range, and each known line prefix becomes an event index. Reads use the evsel config index to find the event name/unit, scan fdinfo entries again, match exact `<event>:` lines, parse values and units, aggregate counts, and update `evsel->counts`.

## Dependencies
The implementation depends on perf PMU, evsel, counts, CPU/thread map, parse-events, debug, procfs, and `api/io` helpers. It also depends on Linux procfs fdinfo format documented by DRM usage stats, character-device major 226, and unit strings such as `KiB`, `MiB`, `Hz`, `KHz`, and `MHz`.

## Integration points
PMU discovery integrates with the global PMU list through `perf_pmus__read_drm_pmus()`. Event parsing integrates through config-term and alias callbacks declared in `drm_pmu.h`. Evsel open is a no-op because the counters are read from procfs rather than perf_event file descriptors. Evsel read integrates with perf's counts arrays and supports either a concrete PID from the thread map or system-wide aggregation.

## Risks
The data source is procfs and can race with process exit, fd close, or DRM driver changes; most open failures are intentionally ignored. Duplicate suppression by minor number affects aggregation semantics and differs between discovery, system-wide read, and per-PID read. Unit parsing is strict and logs unexpected units but still returns the parsed base count. Snapshot inspection shows duplicated-looking source fragments and a likely unit/description mismatch for some `drm-total-*` handling, so build and semantic tests are needed before relying on changes.

## Test/build signals
Build coverage requires Linux headers for DRM device inspection and procfs helpers. Tests should simulate fdinfo files for each supported prefix, duplicate DRM minors, missing `drm-driver`, unit conversion for bytes and Hz, per-PID reads, system-wide reads, invalid parse terms, event listing metadata, and count accumulation with `prev_raw_counts`.
