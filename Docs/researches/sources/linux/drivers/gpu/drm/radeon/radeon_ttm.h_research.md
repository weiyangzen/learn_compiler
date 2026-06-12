# Research: sources/linux/drivers/gpu/drm/radeon/radeon_ttm.h

## Purpose
- Provides the private header boundary for Radeon TTM initialization and teardown.
- Keeps TTM implementation details in `radeon_ttm.c` while exposing only lifecycle entry points.

## Important APIs/Data Structures
- Forward-declares `struct radeon_device`.
- Declares `int radeon_ttm_init(struct radeon_device *rdev)`.
- Declares `void radeon_ttm_fini(struct radeon_device *rdev)`.

## Control Flow
- This header has no executable flow.
- ASIC initialization paths call `radeon_ttm_init()` through higher-level BO initialization, and teardown paths eventually call `radeon_ttm_fini()`.

## Dependencies
- Depends only on C include guards and a forward declaration.
- The implementation depends on the full Radeon and TTM types, but this header intentionally avoids exposing them.

## Integration Points
- Included by `radeon_ttm.c` and by driver code that needs to start or stop the TTM memory manager.
- Forms part of the Radeon memory-management initialization sequence with BO, GART, GEM, and fence subsystems.

## Risks
- Any signature drift between this header and `radeon_ttm.c` breaks build linkage.
- The narrow API means callers cannot perform partial TTM cleanup directly; lifecycle ordering must be handled by Radeon core code.

## Test/Build Signals
- Build success confirms callers and implementation agree on the TTM lifecycle prototypes.
- Runtime signals are indirect: successful Radeon BO initialization and clean teardown.
