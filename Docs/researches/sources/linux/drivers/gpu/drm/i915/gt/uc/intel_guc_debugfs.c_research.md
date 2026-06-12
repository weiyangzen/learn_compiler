# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_debugfs.c

## Purpose
`intel_guc_debugfs.c` registers top-level GuC debugfs files for status, registered contexts, SLPC state, scheduler tuning knobs, and GuC log debugfs integration.

## Important APIs/Data Structures
The exported API is `intel_guc_debugfs_register()`. Local debugfs show/set helpers implement `guc_info`, `guc_registered_contexts`, `guc_slpc_info`, `guc_sched_disable_delay_ms`, and `guc_sched_disable_gucid_threshold`. The file uses `struct drm_printer` and `DEFINE_INTEL_GT_DEBUGFS_ATTRIBUTE*` wrappers.

## Control Flow
Registration exits early if GuC is unsupported. `guc_info_show()` prints load status and log info for supported GuC, then CT/submission/ADS policy details when GuC submission is used. Context and SLPC files reject unsupported modes with `-ENODEV`. Scheduler knob setters clamp values to practical or GuC-derived limits before updating `guc->submission_state`.

## Dependencies
It depends on GT debugfs wrappers, GuC ADS, CT, SLPC, submission, GuC logging debugfs, and `intel_guc` core helpers such as `intel_guc_is_supported()` and `intel_guc_load_status()`.

## Integration Points
This file is the debugfs aggregation point for GuC runtime inspection. It delegates log-specific files to `intel_guc_log_debugfs_register()` and exposes submission scheduler tuning fields used by GuC submission code.

## Risks
Debugfs setters mutate live scheduler thresholds without additional persistence. Files must consistently return `-ENODEV` when a feature is unavailable to avoid misleading userspace diagnostics. `guc_slpc_info` is conditionally exposed through an eval callback but still validates use at read time.

## Test/Build Signals
Build coverage checks debugfs macro usage and referenced print APIs. Runtime signals are file presence under the GT debugfs tree and successful reads/writes gated by GuC support, GuC submission use, and SLPC use.
