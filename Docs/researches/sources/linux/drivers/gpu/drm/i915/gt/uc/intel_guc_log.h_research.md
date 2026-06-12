# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_log.h

## Purpose
`intel_guc_log.h` defines GuC log levels, section indexes, `struct intel_guc_log`, and the public log management API.

## Important APIs/Data Structures
Log levels are `GUC_LOG_LEVEL_DISABLED`, `GUC_LOG_LEVEL_NON_VERBOSE`, and verbosity-derived levels up to `GUC_LOG_LEVEL_MAX`, with helper macros converting between i915 levels and GuC verbosity. Section indexes are crash, debug, and capture.

`struct intel_guc_log` stores current level, control mutex, per-section allocation fields, combined log VMA and CPU mapping, relay state (`buf_in_use`, `started`, work, channel, lock, full count), and per-log-buffer stats. Public functions cover early init, creation/destruction, level control, relay lifecycle, flush events, log info/dump, buffer size/offset, overflow checks, and capture section sizing.

## Control Flow
The header itself only provides declarations and a trivial `intel_guc_log_get_level()` inline. Runtime flow is implemented in `intel_guc_log.c`: allocate, configure, stream, flush, dump, and destroy.

## Dependencies
It includes mutex, relay, workqueue, `intel_guc_fwif.h` for log buffer types/layouts, and `i915_gem.h` for VMA/object access.

## Integration Points
`struct intel_guc` embeds a log object. Debugfs, CT G2H event handling, capture parsing, and GuC initialization all use this API.

## Risks
The header exposes mutable relay/log state to users in the same subsystem, so implementation locking rules must be respected. Log level macros intentionally differ from GuC raw control bits, and misuse can enable default logging when verbose logging is disabled or vice versa.

## Test/Build Signals
Compilation validates log buffer enum use, struct field access, and API prototypes. Runtime visibility comes from debugfs log files and `intel_guc_log_info()` stats.
