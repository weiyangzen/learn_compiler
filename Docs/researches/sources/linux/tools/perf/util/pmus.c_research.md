# Research: sources/linux/tools/perf/util/pmus.c

## Purpose
`pmus.c` maintains perf's global PMU registry, lazily reads sysfs and tool-provided PMUs, scans PMUs in display order, and prints PMU event lists.

## Important APIs/Data Structures
- Static `core_pmus` and `other_pmus` lists partition CPU-core PMUs from all other PMUs.
- `read_pmu_types` tracks which PMU families have already been read.
- `perf_pmus__find()`, `perf_pmus__find_by_type()`, and scan helpers expose lookup and iteration.
- `perf_pmus__print_pmu_events()` and `perf_pmus__print_raw_pmu_events()` feed `perf list`.
- Test helpers add synthetic sysfs, HWMON, and fake PMUs.

## Control Flow
Lookup first checks loaded lists, then selectively reads the minimum PMU family needed from sysfs or tool providers. Full scans load all requested PMU families, sort lists by PMU name with numeric suffix awareness, and iterate core PMUs before other PMUs. Event printing counts aliases, collects callback payloads, sorts by topic/PMU/name, skips duplicates when requested, and calls the print callbacks.

## Dependencies
- `pmu.c` for PMU creation, deletion, event enumeration, formats, and wildcard matching.
- Tool PMU providers for HWMON, DRM, and synthetic tool events.
- `print-events.h`, `evsel.h`, `cpumap.h`, list sorting, pthread once, and sysfs directory helpers.

## Integration Points
- Main registry used by parse-events, attr formatting, libpfm, event printing, and tests.
- Provides the extended core-PMU type support check for heterogeneous systems.
- Resolves `evsel` to PMU and supplies default core PMU fallback for legacy hardware/raw events.

## Risks
- Global lazy state can make repeated tests order-dependent if not destroyed.
- `perf_pmus__num_core_pmus()` caches the count and is not reset by `perf_pmus__destroy()`, which can matter for unusual test lifecycles.
- PMU duplicate skipping depends on suffix heuristics and can hide or show too much for names with ambiguous numeric endings.
- Runtime probing for extended types depends on event-open permissions.

## Test/Build Signals
- Tests should cover suffix comparison, lazy lookup, scan ordering, duplicate skipping, fake/test PMUs, and extended type detection.
- Runtime signals include stable `perf list` ordering and correct event selection on hybrid systems.
- Build requires tool PMU providers and PMU implementation objects.
