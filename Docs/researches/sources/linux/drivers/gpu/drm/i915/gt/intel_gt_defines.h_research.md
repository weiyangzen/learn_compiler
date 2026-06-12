# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_defines.h

## Purpose
This small header defines the maximum number of GT instances supported by the i915 GT code.

## Important APIs/data structures
The only exported constant is `I915_MAX_GT`, currently `2`.

## Control flow
There is no executable control flow.

## Dependencies
It has no external includes and only uses an include guard.

## Integration points
GT arrays and `for_each_gt` traversal depend on this limit to size and iterate root plus an optional extra GT, such as a media GT or tile.

## Risks
Raising this value would require auditing allocation, iteration, sysfs naming, interrupt routing, and platform definition code. Lowering it would break platforms with an extra GT.

## Test/build signals
Build coverage catches array-size and loop assumptions. Runtime signals include successful probe of all platform-defined GTs without out-of-bounds access.
