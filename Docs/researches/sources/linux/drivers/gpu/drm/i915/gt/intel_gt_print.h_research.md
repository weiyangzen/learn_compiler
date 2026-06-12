# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_print.h

## Purpose
This header provides GT-scoped logging and warning macros that prefix messages with the GT id.

## Important APIs/data structures
Macros include `gt_err`, `gt_warn`, `gt_warn_once`, `gt_notice`, `gt_info`, `gt_dbg`, ratelimited variants, `gt_probe_error`, `gt_WARN`, `gt_WARN_ONCE`, `gt_WARN_ON`, and `gt_WARN_ON_ONCE`.

## Control flow
The macros delegate to DRM/dev logging and warning helpers, formatting `GT%u:` from `gt->info.id`.

## Dependencies
It includes DRM print helpers, `intel_gt_types.h`, and i915 utility macros.

## Integration points
Most GT implementation files use these macros for probe, runtime, MCR, and error reporting. They make multi-GT logs distinguish primary, tile, and media GT contexts.

## Risks
Macros evaluate the GT argument in logging expressions, so callers must pass a valid GT pointer. `gt_probe_error` currently aliases to `gt_err`, so changing semantics would affect probe diagnostics.

## Test/build signals
Build coverage catches format/type mismatches. Runtime signals are correctly prefixed GT log messages and warning reports.
