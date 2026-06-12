# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_requests.h

## Purpose
This header declares GT request retirement and per-engine retire queue APIs.

## Important APIs/data structures
It declares `intel_gt_retire_requests_timeout`, inline `intel_gt_retire_requests`, engine retire init/add/fini helpers, and GT request init/park/unpark/fini helpers.

## Control flow
The inline `intel_gt_retire_requests()` calls the timeout variant with zero timeout and no remaining-time output for best-effort retirement.

## Dependencies
It includes Linux `stddef.h` and forward-declares `struct intel_engine_cs`, `struct intel_gt`, and `struct intel_timeline`.

## Integration points
GT core, PM, and engine setup/teardown use this header to coordinate retirement work with GT activity.

## Risks
Callers choosing the zero-timeout inline should not expect waiting; idle paths needing bounded waits must use `intel_gt_retire_requests_timeout()`.

## Test/build signals
Compile coverage validates caller and implementation signatures. Runtime signals are indirect through request idle and teardown behavior.
