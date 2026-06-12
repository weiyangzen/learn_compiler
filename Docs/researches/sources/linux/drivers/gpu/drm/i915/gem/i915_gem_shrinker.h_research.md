# Research: sources/linux/drivers/gpu/drm/i915/gem/i915_gem_shrinker.h

## Purpose
This header declares GEM shrinker entry points and flag bits used by memory allocation, PM, and backend code to request specific reclaim modes.

## Important APIs/Data Structures
It declares `i915_gem_shrink()`, `i915_gem_shrink_all()`, shrinker register/unregister functions, and `i915_gem_shrinker_taints_mutex()`. It defines reclaim selector flags: `I915_SHRINK_UNBOUND`, `I915_SHRINK_BOUND`, `I915_SHRINK_ACTIVE`, `I915_SHRINK_VMAPS`, and `I915_SHRINK_WRITEBACK`.

## Control Flow
The header has no executable flow. Its flags control implementation paths in `i915_gem_shrinker.c`, such as whether to unbind active objects, reclaim only vmapped objects, include bound objects, or ask backends to write back data.

## Dependencies
It includes Linux bit helpers and forward-declares i915 private, GEM wound/wait context, and mutex types. This keeps reclaim declarations available without importing full GEM internals.

## Integration Points
Shmem allocation calls `i915_gem_shrink()` when pagecache allocation fails. PM freeze/suspend paths invoke shrink operations. Backend and object code use the declared functions to coordinate reclaim behavior.

## Risks
Misusing flags can cause reclaim to wake hardware unexpectedly, block on active GPU work, or skip necessary writeback. Callers need to understand that `i915_gem_shrink()` returns pages actually released, not necessarily immediately free system memory.

## Test/Build Signals
Compilation validates flag names and prototypes. Runtime signal comes from call sites exercising combinations of bound, unbound, active, vmap, and writeback reclaim.
