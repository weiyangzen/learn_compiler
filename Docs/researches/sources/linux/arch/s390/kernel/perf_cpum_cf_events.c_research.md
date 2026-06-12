# Research: sources/linux/arch/s390/kernel/perf_cpum_cf_events.c

## Purpose
This file defines the sysfs event catalog for the s390 CPU-measurement Counter Facility PMU. It maps machine-generation-specific and version-specific counter names to raw event encodings and assembles the final `events` attribute group exported by `cpum_cf`.

## Important APIs/data structures
- Repeated `CPUMF_EVENT_ATTR(...)` declarations create `perf_pmu_events_attr` instances for each named counter.
- Machine/version-specific attribute arrays such as `cpumcf_fvn1_pmu_event_attr`, `cpumcf_z14_pmu_event_attr`, and `cpumcf_z17_pmu_event_attr`.
- `cpumcf_pmu_events_group`, `cpumcf_pmu_format_group`, and `cpumcf_pmu_attr_groups`.
- `merge_attr()` concatenates generic, crypto-version, and model-specific attribute lists.
- `cpumf_cf_event_group()` returns the final attribute-group array for `perf_cpum_cf.c`.

## Control flow
- Static declarations define a large matrix of counters grouped by counter first version (`cfvn`), counter second version (`csvn`), and CPU model.
- `cpumf_cf_event_group()` queries the current machine via `qctri()` and `get_cpu_id()`, selects the generic `cfvn` list, optionally adds the crypto `csvn` list, chooses the model-specific list, merges them into one dynamically allocated `events` array, and attaches it to `cpumcf_pmu_events_group`.
- The returned pointer array also includes a fixed `format` group exposing `event` as `config:0-63`.

## Dependencies
- `linux/perf_event.h` for PMU attribute types.
- `<asm/cpu_mf.h>` for `CPUMF_EVENT_ATTR`, `CPUMF_EVENT_PTR`, `qctri()`, and counter-version metadata.
- `perf_event.c` for the shared sysfs show callback referenced by the generated attributes.

## Integration points
- Called by `perf_cpum_cf.c` during `cpumf_pmu_init()` to populate `cpumf_pmu.attr_groups`.
- The generated sysfs tree determines what `perf list` and user-space raw-event discovery see for `cpum_cf`.

## Risks
- Attribute selection depends on exact machine/version decoding; stale model tables would hide valid counters or expose unsupported ones.
- `merge_attr()` allocates one combined list and never falls back if allocation fails, so sysfs exposure for the PMU depends on successful early boot allocation.
- The file is data-heavy; copy/paste mistakes in event numbers or names would silently mislabel counters.

## Test/build signals
- Build signal is successful compilation of generated attribute arrays and `cpumf_cf_event_group()`.
- Runtime signal is the presence of expected `/sys/bus/event_source/devices/cpum_cf/events/*` entries matching the current machine generation.
- Basic validation is `perf list | grep cpum_cf` on different s390 generations or emulated capability combinations.
