# Research: sources/linux/drivers/gpu/drm/i915/gem/selftests/huge_gem_object.h

## Purpose
This header declares the huge GEM selftest object factory and small accessors for the real physical size and advertised DMA size.

## Important APIs/Data Structures
It declares `huge_gem_object()` and defines inline accessors `huge_gem_object_phys_size()` and `huge_gem_object_dma_size()`. The accessors read `obj->scratch` and `obj->base.size`.

## Control Flow
There is no executable control flow beyond inline field reads. The factory creates the specialized object in the companion C file.

## Dependencies
It includes Linux types and i915 GEM object type definitions, and forward-declares `drm_i915_private`.

## Integration Points
i915 selftests include this header when they need a large logical GEM object with a smaller physical allocation.

## Risks
The accessors rely on the convention that the helper stores physical size in `obj->scratch`; using them on ordinary GEM objects would return unrelated state.

## Test/Build Signals
Selftest compilation validates the declarations. Runtime coverage comes from selftests that create huge GEM objects and compare physical versus DMA sizes.
