# Research: sources/linux/tools/perf/arch/x86/util/evsel.c

## Purpose

`evsel.c` implements x86-specific event selection behavior for perf. It covers sample weight setup, topdown perf-metrics detection and grouping requirements, hardware event name formatting for hybrid PMUs, adaptive counter reload mask propagation, AMD IBS warnings/errors, and Intel topdown-specific open-error messages.

## Important APIs and Data Structures

Important exported functions are:

- `arch_evsel__set_sample_weight()` sets the `WEIGHT_STRUCT` sample bit.
- `evsel__sys_has_perf_metrics()` checks whether an event's PMU supports perf metrics.
- `arch_evsel__must_be_in_group()` identifies topdown events that must be grouped.
- `arch_evsel__hw_name()` formats hardware event names, including PMU-qualified names on hybrid systems.
- `arch_evsel__apply_ratio_to_prev()` updates `config2` ACR masks for an event and its previous event.
- `arch__post_evsel_config()` emits AMD IBS L3-miss filtering warnings.
- `arch_evsel__open_strerror()` dispatches to AMD or Intel-specific error text.

Key data includes `struct evsel`, `struct perf_event_attr`, `struct perf_pmu`, `struct strbuf`, `stat_config`, `retire_lat`, and PMU format/config fields.

## Control Flow

Topdown helpers first check `topdown_sys_has_perf_metrics()`, then confirm the event belongs to the core raw PMU through `evsel__find_pmu()` and `PERF_TYPE_RAW`. Grouping is required for topdown slots and topdown metrics.

`arch_evsel__apply_ratio_to_prev()` validates that the PMU exposes an `acr_mask` format in `config2`, finds the previous event, rejects preexisting `config2`, computes masks from group indexes, and writes the previous and current event masks.

`arch__post_evsel_config()` only runs once on AMD CPUs. It finds `ibs_fetch` or `ibs_op` PMUs matching the event and warns when the L3-miss-only bit is set.

`arch_evsel__open_strerror()` selects AMD IBS privilege-filter diagnostics on AMD CPUs; otherwise it reports Intel topdown grouping errors such as slots not being a group leader or duplicate topdown metrics in the same group.

## Dependencies

The file depends on perf `evsel`, `evlist`, PMU discovery/format helpers, event configuration, environment CPU detection (`x86__is_amd_cpu()`), stat formatting, string buffers, topdown helpers, and debug output.

The IBS bit definitions are local constants: `IBS_FETCH_L3MISSONLY` and `IBS_OP_L3MISSONLY`.

## Integration Points

These hooks integrate with generic perf event parsing, configuration, opening, and error reporting. `evlist.c` uses `arch_evsel__must_be_in_group()` and `evsel__sys_has_perf_metrics()` to order and augment event lists. The topdown test validates the classification behavior exposed here and in related topdown helpers.

`arch_evsel__hw_name()` integrates hybrid PMU encoding in `perf_event_attr.config` with user-facing event names.

## Risks

PMU type assumptions are central: `PERF_TYPE_RAW` is treated as the core PMU that supports topdown metrics. Hybrid systems or renamed PMUs can expose edge cases. `arch_evsel__apply_ratio_to_prev()` assumes the target event has a valid previous event in the intended group and that `config2` is unused.

Error formatting walks the event list and can report misleading guidance if names were not uniquified or group state changed earlier. The AMD warning is guarded by a static once flag, so later affected events will not emit repeated warnings.

## Test/Build Signals

Build success validates hook signatures and PMU helper availability. Runtime signals include correct `perf stat` topdown grouping, informative open failures for invalid topdown or IBS configurations, single AMD L3-miss filtering warning, correct hybrid hardware event names, and expected ACR `config2` masks in ratio sampling setups.
