# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_llc_types.h

## Purpose
`intel_llc_types.h` defines the GT-owned LLC state container used by `intel_llc.c`.

## Important APIs/Data Structures
- `struct intel_llc` is currently empty; it acts as an embedded anchor inside `struct intel_gt`.

## Control Flow
There is no executable control flow. The implementation recovers the owning GT with `container_of(llc, struct intel_gt, llc)`, so the empty structure is still part of the object model.

## Dependencies
This header has only an include guard and no external includes.

## Integration Points
`intel_gt` embeds this type, `intel_llc.h` declares operations over it, and `intel_llc.c` uses it to locate GT, i915, uncore, and RPS state.

## Risks
The type intentionally carries no explicit fields, so all state is derived from the containing GT. Any future fields must preserve embedding assumptions and initialization order.

## Test/Build Signals
Build coverage comes from `intel_gt_types.h` and `intel_llc.c`. There are no direct runtime signals except successful use as the GT LLC subobject.
