# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_ttm_move.h

## Purpose
This header declares i915 TTM movement and post-move state adjustment APIs shared between the TTM backend, TTM device callbacks, PM backup/restore code, and selftests.

## Important APIs/Data Structures
It declares `i915_ttm_move_notify()`, `i915_gem_obj_copy_ttm()`, `i915_ttm_move()`, `i915_ttm_adjust_domains_after_move()`, and `i915_ttm_adjust_gem_after_move()`. Under selftest declaration macros, it also exposes migration failure-mode controls. It forward-declares TTM and i915 GEM types used by those signatures.

## Control Flow
There is no executable control flow. The declared functions split the TTM movement lifecycle into pre-move notification, move execution, explicit object copy, and post-move GEM state adjustment.

## Dependencies
The header includes Linux types and i915 selftest declaration support. Implementations depend on TTM, GEM objects, and refcounted SG tables but the header avoids pulling in full definitions.

## Integration Points
`i915_gem_ttm.c` registers `i915_ttm_move()` as the TTM move callback and calls adjustment helpers. `i915_gem_ttm_pm.c` uses `i915_gem_obj_copy_ttm()` for backup/restore copies. Selftests use the declared fault-injection controls.

## Risks
Callers of `i915_gem_obj_copy_ttm()` must lock both GEM objects and ensure underlying TTM objects are populated as documented in the implementation. Post-move adjustment helpers must be called after movement or GEM region/cache/domain state will become stale.

## Test/Build Signals
Compilation validates TTM callback signatures and selftest conditional declarations. Runtime validation comes from migration, PM backup/restore, and TTM move selftests.
