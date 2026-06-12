# Research: sources/linux/include/drm/ttm/ttm_placement.h

## Purpose
Defines the TTM memory placement vocabulary used to describe where a buffer object may or should reside.

## Important APIs/Data Structures
Memory types include `TTM_PL_SYSTEM`, `TTM_PL_TT`, `TTM_PL_VRAM`, and driver-private types starting at `TTM_PL_PRIV`. Placement flags include contiguous, topdown, temporary, desired, and fallback. `struct ttm_place` describes one candidate range/type/flags, and `struct ttm_placement` wraps an array of candidates.

## Control Flow
Callers present a placement array during validation or eviction. TTM tries candidates according to policy, respects range constraints, and may use fallback or temporary placements during eviction/multihop moves.

## Dependencies
Depends on Linux fixed-width types.

## Integration Points
Integrates driver placement policy with TTM resource managers and BO validation/migration.

## Risks
Range fields are page-frame numbers and must match resource-manager sizing. Misusing desired/fallback/temporary flags can make eviction ineffective or force unnecessary moves.

## Test/Build Signals
Build signals are structure compatibility. Runtime signals include BOs landing in valid memory domains and fallback placement working under pressure.
