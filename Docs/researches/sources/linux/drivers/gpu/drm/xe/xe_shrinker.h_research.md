# Research: sources/linux/drivers/gpu/drm/xe/xe_shrinker.h

## Purpose
Declares the Xe per-device shrinker API.

## Important APIs/Data Structures
- `xe_shrinker_mod_pages()` adjusts shrinkable and purgeable page accounting.
- `xe_shrinker_create()` registers a device shrinker.
- Forward-declares `struct xe_shrinker` and `struct xe_device`.

## Control Flow
No implementation is present; memory management code updates accounting and initialization creates the shrinker.

## Dependencies
No direct includes beyond the include guard.

## Integration Points
Used by Xe memory/BO code to participate in kernel memory reclaim.

## Risks
Incorrect accounting deltas can make the shrinker over-report or under-report reclaimable memory and can trip cleanup assertions.

## Test/Build Signals
Compiler coverage checks declaration consistency; runtime coverage comes from BO shrink/purge paths.
