# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_region.h

## Purpose
This header defines the public interface for GEM objects that belong to an `intel_memory_region`, including creation helpers and a callback-based region iteration framework.

## Important APIs/Data Structures
The header defines `I915_BO_INVALID_OFFSET`, `struct i915_gem_apply_to_region_ops`, and `struct i915_gem_apply_to_region`. It declares region attach/release functions, region object creation at automatic or fixed offsets, and `i915_gem_process_region()`.

## Control Flow
There is no executable control flow. The callback contract is the central behavioral detail: `process_obj()` receives each locked object and may be rerun if it participates in a wound/wait transaction and returns `-EDEADLK`.

## Dependencies
It forward-declares `intel_memory_region`, `drm_i915_gem_object`, `sg_table`, and `i915_gem_apply_to_region`. It includes Linux types only, keeping compile dependencies light.

## Integration Points
Memory-region implementations include this header to expose object creation and iteration. PM code embeds `i915_gem_apply_to_region` in private structs to apply backup/restore/recover operations over a region.

## Risks
The primary risk is misuse of the region iteration contract: callers must expect object locks, possible deadlock backoff, and object region changes. The `ww` field is currently managed by the implementation, so external callers should not assume they can supply their own transaction.

## Test/Build Signals
Compilation of memory-region backends and TTM PM code validates the declarations. Runtime coverage comes through region object creation and `i915_gem_process_region()` users.
