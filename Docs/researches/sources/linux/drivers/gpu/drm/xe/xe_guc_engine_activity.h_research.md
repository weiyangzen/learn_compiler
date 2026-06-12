# Research: sources/linux/drivers/gpu/drm/xe/xe_guc_engine_activity.h

## Purpose
Declares the public interface for GuC engine activity initialization, enablement, SR-IOV function stats, and counter reads.

## Important APIs/Data Structures
- `xe_guc_engine_activity_init()`
- `xe_guc_engine_activity_supported()`
- `xe_guc_engine_activity_enable_stats()`
- `xe_guc_engine_activity_function_stats()`
- `xe_guc_engine_activity_active_ticks()`
- `xe_guc_engine_activity_total_ticks()`

## Control Flow
No executable flow exists in the header. The API sequence implied by the declarations is initialize, enable stats, optionally enable per-function stats, and then query counters.

## Dependencies
Includes only Linux integer types and forward declares `struct xe_hw_engine` and `struct xe_guc`. Detailed record layouts and BO state live in the implementation and type header.

## Integration Points
Used by GuC/GT initialization, PMU sampling, and SR-IOV PF code. The `fn_id` argument connects the same API to native device counters and per-function counters.

## Risks
Callers must check support or tolerate zero-valued counters. The header does not express lifetime requirements for GuC buffers; callers rely on GuC initialization ordering.

## Test/Build Signals
Compile-time users validate function prototypes. Runtime testing should verify supported and unsupported firmware paths, PMU reads, and per-function SR-IOV enable/disable.
