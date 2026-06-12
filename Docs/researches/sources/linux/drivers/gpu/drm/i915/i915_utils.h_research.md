# Research: sources/linux/drivers/gpu/drm/i915/i915_utils.h

## Purpose
`i915_utils.h` collects lightweight utility macros and declarations shared across i915. It covers diagnostics, user reserved-field checks, bit iteration, power-of-two testing, CI tainting, guest detection, VT-d detection, and direct stolen access declaration.

## Important APIs/data structures
Important macros/functions include `MISSING_CASE()`, `i915_probe_error()`, `fetch_and_zero()`, `check_user_mbz()`, `__mask_next_bit()`, `is_power_of_2_u64()`, `__add_taint_for_CI()`, `i915_run_as_guest()`, `add_taint_for_CI()`, `i915_vtd_active()`, and `i915_direct_stolen_access()`.

## Control flow
Most helpers are inline or macro-based. `check_user_mbz()` reads a user value and returns `-EFAULT`, `-EINVAL`, or 0. `i915_run_as_guest()` uses x86 hypervisor detection when available and otherwise returns false. `__add_taint_for_CI()` calls `add_taint()` with `LOCKDEP_STILL_OK`.

## Dependencies
It includes Linux overflow, scheduler, string helper, types, workqueue, scheduler clock, and x86 hypervisor headers when applicable. It forward-declares `struct drm_i915_private`.

## Integration points
UAPI parsing, request code, utility C functions, probe paths, CI/selftest code, and memory access workarounds include this header.

## Risks
Macro helpers evaluate arguments in specific ways; callers must avoid side effects unless intended. User-pointer validation through `check_user_mbz()` only checks scalar zero fields, not enclosing structure validity.

## Test/build signals
Build across x86 and non-x86 configurations validates conditional guest detection. Runtime signals include correct UAPI error returns and CI taint behavior.
