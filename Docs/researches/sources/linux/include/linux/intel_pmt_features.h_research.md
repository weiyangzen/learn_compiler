# Research: sources/linux/include/linux/intel_pmt_features.h

## Purpose
Defines Intel Platform Monitoring Technology feature IDs, capability bits, layout types, and capability descriptor tables.

## Important APIs/Data Structures
`PMT_CAP_*` macros describe telemetry, watcher, crashlog, streaming, threshold, TPMI, trace, RMID, accelerator, uncore, and other feature bits. `enum pmt_feature_id`, `enum feature_layout`, `struct pmt_cap`, exported descriptor arrays, and `pmt_feature_id_is_valid()` form the feature taxonomy.

Structures: `struct pmt_cap`.
Enums: `enum pmt_feature_id`, `enum feature_layout`.
Representative macros/constants: `PMT_CAP_TELEM`, `PMT_CAP_WATCHER`, `PMT_CAP_CRASHLOG`, `PMT_CAP_STREAMING`, `PMT_CAP_THRESHOLD`, `PMT_CAP_WINDOW`, `PMT_CAP_CONFIG`, `PMT_CAP_TRACING`, `PMT_CAP_INBAND`, `PMT_CAP_OOB`, `PMT_CAP_SECURED_CHAN`, `PMT_CAP_PMT_SP`, `PMT_CAP_PMT_SP_POLICY`, `PMT_CAP_PCPT_CORE_PERF`, `PMT_CAP_PCPT_CORE_C0_RES`, `PMT_CAP_PCPT_CORE_ACTIVITY`, `PMT_CAP_PCPT_CACHE_PERF`, `PMT_CAP_PCPT_QUALITY_TELEM`.

## Control Flow
PMT/VSEC code reads capability registers, maps feature IDs to layout/capability tables, and exposes supported feature groups.

## Dependencies
- Direct includes: `linux/bits.h`, `linux/types.h`.

## Integration Points
Used by Intel VSEC/PMT discovery, telemetry, crashlog, tracing, and TPMI-related drivers.

## Risks
Capability bits overlap by feature family, so the correct table must be selected. Invalid feature IDs must be rejected before indexing exported arrays.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
