# Research: sources/linux/tools/perf/util/smt.c

## Purpose

This file provides helper decisions about simultaneous multithreading (SMT, also known as hyperthreading) and whether a perf recording scope covers whole physical cores. These decisions are used by perf features that require all sibling hardware threads of a core to be included.

## Important APIs/Data Structures

- `smt_on()` returns whether SMT is enabled, caching the result in static local variables.
- `core_wide(bool system_wide, const char *user_requested_cpu_list)` returns whether the current recording is system-wide and includes all SMT siblings for selected cores.
- It uses sysfs path `devices/system/cpu/smt/active` when available and falls back to CPU topology helpers.

## Control Flow

`smt_on()` first checks its static cache. On the first call, it tries `sysfs__read_int("devices/system/cpu/smt/active", &fs_value)` and treats value `1` as SMT enabled. If sysfs is unavailable, it calls `cpu_topology__smt_on(online_topology())`. The result is cached for the rest of the process.

`core_wide()` first rejects non-system-wide recordings. If SMT is disabled, system-wide recording is inherently core-wide. If SMT is enabled, it delegates to `cpu_topology__core_wide(online_topology(), user_requested_cpu_list)` to verify that the user CPU selection covers all siblings for each core.

## Dependencies

The file depends on perf's sysfs helper API, CPU topology APIs from `cputopo.h`, and declarations in `smt.h`. It also uses standard boolean and string include support.

## Integration Points

Perf commands can use these helpers when deciding whether a feature that assumes core-wide coverage is valid for the current target and CPU filter. The logic combines global target scope (`system_wide`) with CPU-list topology checks.

## Risks

- `smt_on()` caches the first result permanently; runtime SMT hotplug or sysfs changes after the first call are not observed.
- Sysfs parsing treats only integer value `1` as enabled; other kernel representations would fall back only if the read fails, not if it returns an unexpected value.
- `core_wide()` correctness depends on `online_topology()` accurately reflecting current online CPUs and sibling relationships.
- A null or unusual `user_requested_cpu_list` is passed through to topology code, so caller expectations must match that API.

## Test/Build Signals

- Build requires CPU topology and sysfs utility support.
- Tests should cover sysfs-active, sysfs-missing fallback, SMT disabled, SMT enabled with all siblings selected, SMT enabled with partial sibling selection, and non-system-wide recordings.
- Cache behavior should be explicit in tests: changing mocked sysfs/topology after the first `smt_on()` call should not change the returned value.
