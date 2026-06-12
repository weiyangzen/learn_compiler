# Research: sources/linux/tools/perf/arch/x86/util/intel-pt.c

## Purpose
This file implements perf record-side Intel Processor Trace (PT) AUX tracing for x86. It builds default PT PMU configurations, validates user config terms against sysfs capabilities, configures full, snapshot, and AUX sample tracing, records sideband requirements, and emits the metadata needed by PT decoders.

## Important APIs/Data Structures
- `intel_pt_recording_init(int *err)` returns a configured `struct auxtrace_record` for the Intel PT PMU.
- `intel_pt_pmu_default_config()` provides a cached default `perf_event_attr.config` used by x86 PMU initialization.
- `struct intel_pt_recording` stores PT PMU state, evlist pointer, scheduler-switch mode, snapshot parameters, filter-private-size accounting, and config-controlled `all_switch_events` behavior.
- `struct intel_pt_snapshot_ref` tracks reference bytes and wrap state for snapshot AUX buffers.
- Helpers include `intel_pt_parse_terms*`, `intel_pt_default_config`, `intel_pt_validate_config`, `intel_pt_psb_period`, `intel_pt_info_fill`, and `intel_pt_find_snapshot`.

## Control Flow
Default config construction starts with `tsc`, optionally adds MTC and PSB periods chosen from sysfs bitmasks, and adds `pt,branch` when those format terms exist. Recording-option setup finds the unique PT evsel, forces period 1, excludes guest tracing when KVM PT pass-through requires it, marks the evsel for AUX mmap, rejects incompatible modes such as snapshot plus sample or `--clockid`, and validates config fields against PMU caps. It then computes mmap sizes for snapshot, sample, or full-trace modes, sets AUX watermarks for full trace, determines whether timing is available, adds context-switch or sched-switch sideband when needed, enables text-poke recording when possible, moves the PT event to the front, and adds an AUX dummy tracking event. Info filling records PMU type, TSC conversion, parsed config bits, sched-switch availability, per-CPU mmap status, MTC/cyc metadata, filter string bytes, and event-trace capability. Snapshot handling disables/enables the PT evsel around snapshots and uses either reference-buffer comparison or first-wrap scanning to normalize circular head positions.

## Dependencies
The implementation uses perf session/event/evlist/evsel/config/cpumap/mmap/parse-events/pmu/debug/auxtrace/probe/record/target/TSC utilities, sysfs helpers, CPUID helpers, `page_size`, and constants from `util/intel-pt.h`. Optional `HAVE_LIBTRACEEVENT` support allows a sched tracepoint fallback for switch tracking.

## Integration Points
`perf_pmu__arch_init()` assigns `intel_pt_pmu_default_config` and marks the PMU selectable and AUX-trace capable. Generic record code consumes the returned `auxtrace_record` callbacks. Decode-side tooling consumes the private auxtrace info layout filled here, including filter strings and timing conversion fields. Perf config key `intel-pt.all-switch-events` influences switch sideband selection.

## Risks
Many decisions depend on sysfs caps and format files; missing or inconsistent PMU metadata can either disable validation or produce user-facing errors. Snapshot wrap detection has two paths with different assumptions about buffer size and PSB cadence. Sideband adequacy is subtle: per-CPU tracing without sched-switch information is allowed with a warning but may be undecodable for user tracing. The default config is cached statically, so it assumes the PMU capability view does not change during process lifetime.

## Test/Build Signals
Build signals include x86 perf util compilation with Intel PT headers and optional libtraceevent branches. Runtime validation should cover `perf record -e intel_pt//`, snapshot mode, AUX sample mode with `aux-output`, invalid `cyc_thresh`/`mtc_period`/`psb_period` terms, filters, and per-CPU tracing sideband warnings. Correct metadata is signaled by `PERF_AUXTRACE_INTEL_PT` info records and usable PT decode output.
