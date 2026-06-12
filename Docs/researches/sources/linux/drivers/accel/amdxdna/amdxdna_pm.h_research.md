# Research: sources/linux/drivers/accel/amdxdna/amdxdna_pm.h

## Purpose
- Declares the generic AMD XDNA PM entry points and provides a small locked wrapper for runtime resume acquisition.

## Important APIs/Data Structures
- Exported functions: `amdxdna_pm_suspend()`, `amdxdna_pm_resume()`, `amdxdna_pm_resume_get()`, `amdxdna_pm_suspend_put()`, `amdxdna_pm_init()`, `amdxdna_pm_fini()`.
- Inline helper: `amdxdna_pm_resume_get_locked()`.

## Control Flow
- The inline wrapper asserts that `xdna->dev_lock` is already held before calling `amdxdna_pm_resume_get()`, encoding a locking convention used by info-query and PM-policy code.

## Dependencies
- Included by AMD XDNA backend and generic driver files.

## Integration Points
- Separates the generic PM implementation from its callers while preserving a shared lock-order contract.

## Risks
- The wrapper only warns on lock misuse; it does not enforce correctness beyond debug builds.

## Test/Build Signals
- Build signals: all PM callers compile against the same prototypes.
- Runtime signals: lock-ordered PM acquisition in query and DPM code.
