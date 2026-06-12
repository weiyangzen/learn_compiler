# Research: sources/linux/arch/x86/events/probe.h

## Purpose
This header defines the compact metadata format used by x86 PMU drivers to probe MSR-backed events and to declare one-attribute sysfs event groups.

## Important APIs/Data Structures
- `struct perf_msr` describes a probe target: MSR index, backing sysfs group, optional predicate, `no_check` bypass, and a value mask.
- `perf_msr_probe()` is the exported probing API implemented in `probe.c`.
- `__PMU_EVENT_GROUP` and `PMU_EVENT_GROUP` are helper macros that generate single-attribute `attribute_group` objects for PMU event exposure.

## Control Flow
- Callers populate static `perf_msr` arrays and pass them to `perf_msr_probe()`.
- The group macros expand into static arrays and groups that can be referenced in `perf_msr.grp`.

## Dependencies
- Uses Linux sysfs types from `<linux/sysfs.h>`.
- Depends on the caller already defining `attr_<name>` objects when using the group macros.

## Integration Points
- Used by RAPL and similar PMU implementations to tie probe logic and sysfs event-group construction together.
- The struct is intentionally generic enough to be reused by multiple x86 PMU families without perf-core changes.

## Risks
- The macros create static symbols; careless reuse of names can cause collisions.
- The group helpers assume a one-attribute group shape, so more complex sysfs layouts need separate code.

## Test/Build Signals
- Build success confirms that generated attribute names and group symbols line up.
- Runtime signals come from `perf_msr_probe()` users correctly showing or hiding event groups based on actual hardware support.
