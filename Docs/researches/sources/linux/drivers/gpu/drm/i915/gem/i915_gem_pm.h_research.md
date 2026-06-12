# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_pm.h

## Purpose
This header exposes the GEM power-management entry points used by the broader i915 driver. It is a small declaration boundary for suspend, freeze, resume, and idle-work handling.

## Important APIs/Data Structures
It forward-declares `struct drm_i915_private` and `struct work_struct`. Declared APIs are `i915_gem_resume()`, `i915_gem_idle_work_handler()`, `i915_gem_suspend()`, `i915_gem_suspend_late()`, `i915_gem_backup_suspend()`, `i915_gem_freeze()`, and `i915_gem_freeze_late()`.

## Control Flow
The header has no executable control flow. Its control role is sequencing visibility: driver PM code can call early suspend, late suspend, freeze, late freeze, backup suspend, and resume functions implemented elsewhere.

## Dependencies
It depends only on Linux type declarations and avoids including heavy GEM or GT headers. This reduces include coupling for PM callers.

## Integration Points
The declarations connect driver-level PM code with the GEM PM implementation in `i915_gem_pm.c`. `i915_gem_idle_work_handler()` is declared here for workqueue integration, though its implementation is outside the listed files.

## Risks
Because the header is only declarations, risks are mainly ABI and include hygiene: signature drift between implementation and declaration would break builds, and adding heavy includes here could increase rebuild scope or circular dependencies.

## Test/Build Signals
Successful builds of driver PM paths are the primary signal. Any missing implementation or mismatched prototype should be caught by compilation and linking.
