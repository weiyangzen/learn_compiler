# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_engine_activity.c

## Purpose
Implements GuC-backed engine activity accounting for PMU and SR-IOV monitoring. It allocates GuC-visible buffers, enables device-level and per-function stats, reads GuC activity records, and converts them into active and total tick counters.

## Important APIs/Data Structures
- `xe_guc_engine_activity_init()` detects support and allocates state and buffers.
- `xe_guc_engine_activity_enable_stats()` sends the device-level buffer to GuC and initializes CPU timestamps.
- `xe_guc_engine_activity_function_stats()` enables or disables per-function PF/VF activity buffers.
- `xe_guc_engine_activity_active_ticks()` returns accumulated active ticks per hardware engine and function ID.
- `xe_guc_engine_activity_total_ticks()` returns total allocated quanta converted to GuC timestamp ticks.
- Internal `engine_activity_map()` and `engine_metadata_map()` compute mapped buffer offsets.

## Control Flow
Initialization rejects VFs and GuC interface versions below 1.14.1, allocates an `engine_activity_group` array, allocates metadata/activity BOs, records the GPM timestamp shift, and registers cleanup. Enabling stats sends GGTT addresses to GuC via blocking CT actions. Reading active ticks samples metadata change numbers, reads activity records only when GuC updates them, accumulates deltas, and estimates currently running time from the GPM timestamp. Reading total ticks computes CPU elapsed time, applies GuC `quanta_ratio`, carries a remainder to avoid drift, and converts nanoseconds to GuC TSC ticks.

## Dependencies
Depends on GuC action ABI, GuC CT, Xe BO allocation and mapping, MMIO, hardware-engine class mapping, SR-IOV PF helpers, forcewake-adjacent GT infrastructure, and tracepoints. Firmware record layouts come from `xe_guc_fwif.h`.

## Integration Points
PMU reads call the public active/total tick functions. SR-IOV PF setup can enable function stats when VFs exist. GuC firmware writes into the shared buffers after receiving `XE_GUC_ACTION_SET_DEVICE_ENGINE_ACTIVITY_BUFFER` or `XE_GUC_ACTION_SET_FUNCTION_ENGINE_ACTIVITY_BUFFER`.

## Risks
Counter math depends on change-number ordering and 32-bit timestamp deltas. Per-function indexing must match PF/VF numbering and allocated buffer count. Unsupported firmware or VF mode must return zero cleanly. Buffer allocation cleanup is split between managed device cleanup and explicit per-function disable.

## Test/Build Signals
Build requires ABI structure sizes and action definitions to match. Runtime signals include successful CT actions, PMU counters changing under load, tracepoint output from `trace_xe_guc_engine_activity`, and SR-IOV function-stats enable/disable behavior.
