# Research: sources/linux/tools/perf/util/drm_pmu.h

## Purpose
This header declares the synthetic DRM PMU interface used by perf's PMU discovery, event parsing, and evsel read paths.

## Important APIs/data structures
- `drm_pmu__exit()` releases DRM PMU private state.
- `drm_pmu__have_event()`, `drm_pmu__for_each_event()`, and `drm_pmu__num_events()` expose discovered events.
- `drm_pmu__config_terms()` and `drm_pmu__check_alias()` map parsed event terms to `perf_event_attr` config and PMU info.
- `perf_pmu__is_drm()` and `evsel__is_drm()` classify synthetic DRM PMUs and evsels.
- `perf_pmus__read_drm_pmus()` populates the PMU list from procfs.
- `evsel__drm_pmu_open()` and `evsel__drm_pmu_read()` provide evsel hooks.

## Control flow
PMU setup calls `perf_pmus__read_drm_pmus()` during discovery, parse-events code uses the config and alias helpers when a DRM PMU event is requested, and the stat/read path calls the evsel hooks. Open currently has no kernel perf-event setup; read performs the procfs aggregation.

## Dependencies
The header includes `pmu.h` and `<stdbool.h>`, and forward-declares list and thread-map types. Its parse and evsel function signatures rely on PMU, parse-events, evsel, and thread-map definitions from surrounding perf headers.

## Integration points
The file is the public internal contract between the DRM PMU implementation and generic perf PMU/evsel code. It also documents the external kernel interface: DRM client usage stats in fdinfo as described by `Documentation/gpu/drm-usage-stats.rst`.

## Risks
The DRM PMU type range must remain coordinated with generic PMU type definitions. Callers must only use config/read helpers on PMUs that satisfy `perf_pmu__is_drm()`. Because events are discovered dynamically from live fdinfo, available events can vary by driver, kernel, and workload.

## Test/build signals
Compile tests should cover inclusion from generic PMU and evsel code. Functional tests should verify PMU classification, event discovery, parse-term config, alias unit reporting, no-op open behavior, and read behavior for PID-specific and system-wide modes.
