# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_clflush.h

## Purpose
`i915_gem_clflush.h` declares the GEM object cache flush API and its control flags.

## Important APIs/Data Structures
- `i915_gem_clflush_object(struct drm_i915_gem_object *obj, unsigned int flags)` performs or schedules CPU cache flushing.
- `I915_CLFLUSH_FORCE` bypasses normal coherency skip checks.
- `I915_CLFLUSH_SYNC` requests synchronous flushing.

## Control Flow
No runtime logic is implemented here. The header defines the function contract and flag values used by `i915_gem_clflush.c` and callers.

## Dependencies
- Includes `<linux/types.h>` and forward declares `struct drm_i915_private` and `struct drm_i915_gem_object`.
- Requires `BIT()` through included kernel headers for flag definitions.

## Integration Points
- Included by GEM coherency/domain code and by the implementation file.
- Flags are part of the internal i915 GEM cache-management contract.

## Risks
- Flag semantics are internal but affect synchronization and coherency; new callers must choose forced/synchronous behavior carefully.
- The unused forward declaration of `drm_i915_private` is harmless but indicates this header has stayed minimal rather than fully pruned.

## Test/Build Signals
- Compile coverage catches signature and flag usage errors.
- Functional validation is through the implementation's coherency tests.
