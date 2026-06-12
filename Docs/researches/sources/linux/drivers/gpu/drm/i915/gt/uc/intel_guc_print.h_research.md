# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_guc_print.h

## Purpose
`intel_guc_print.h` provides GuC-prefixed logging and warning macros that route messages through GT-level print helpers.

## Important APIs/Data Structures
Macros include `guc_printk()`, `guc_err()`, `guc_warn()`, `guc_notice()`, `guc_info()`, `guc_dbg()`, ratelimited variants, `guc_probe_error()`, and GuC-prefixed warning helpers (`guc_WARN`, `guc_WARN_ONCE`, `guc_WARN_ON`, `guc_WARN_ON_ONCE`).

## Control Flow
The macros expand directly to `gt_*` logging and warning functions using `guc_to_gt(_guc)`. There is no standalone runtime flow.

## Dependencies
It includes `gt/intel_gt.h` and `gt/intel_gt_print.h` for GuC-to-GT conversion and GT logging helpers.

## Integration Points
Most GuC implementation files use these macros for consistent diagnostics, including firmware load, CT, logging, capture, RC, HWConfig, and SLPC.

## Risks
Macro arguments may be evaluated in logging contexts, so callers should avoid side effects. The macros require a valid `struct intel_guc *`; using them after GuC/GT teardown would be unsafe.

## Test/Build Signals
Compilation validates GT print helper availability. Runtime output should consistently prefix GuC messages with `GUC:` in GT logs.
