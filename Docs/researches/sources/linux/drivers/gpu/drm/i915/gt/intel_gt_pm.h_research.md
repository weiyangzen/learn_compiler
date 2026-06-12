# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_pm.h

## Purpose
This header exposes GT PM lifecycle functions and inline wakeref helpers.

## Important APIs/data structures
Inline APIs include `intel_gt_pm_is_awake`, get/put tracked and untracked variants, async put helpers, `intel_gt_pm_get_if_awake`, `with_intel_gt_pm`, `with_intel_gt_pm_if_awake`, and `intel_gt_pm_wait_for_idle`. It declares PM init/fini, suspend/resume, runtime suspend/resume, and awake-time APIs.

## Control flow
The inline helpers wrap `struct intel_wakeref` operations stored in `gt->wakeref`. The `with_` macros create scoped loops that acquire a PM reference, execute the body, and release it.

## Dependencies
It includes `intel_gt_types.h` and `intel_wakeref.h`.

## Integration points
Core GT, requests, debugfs, buffer flushes, and hardware register access paths use these helpers to keep GT awake while touching hardware or waiting for work.

## Risks
Tracked handles must be paired with the matching put helper. `with_intel_gt_pm_if_awake` uses async put, so callers should not expect immediate park completion. `is_mock_gt()` is selftest-only and must not leak into production assumptions.

## Test/build signals
Build coverage catches wakeref API drift. Runtime signals include no wakeref tracking warnings and successful PM idle waits.
