# Research: sources/linux/drivers/gpu/drm/arm/malidp_mw.h

## Purpose
Declares the Mali-DP writeback connector initialization and atomic commit entry points used by the main driver.

## Important APIs/Data Structures
- `malidp_mw_connector_init(struct drm_device *drm)` initializes memory-write/writeback connector support.
- `malidp_mw_atomic_commit(struct drm_device *drm, struct drm_atomic_state *old_state)` applies writeback state during atomic commit.

## Control Flow
This header has no executable flow. It provides the interface consumed by the main driver after CRTC/plane initialization and during atomic commit tail processing.

## Dependencies
- Forward-depends on DRM device and atomic state types supplied by including translation units.
- Implemented by `malidp_mw.c`.

## Integration Points
- `malidp_drv.c` calls connector init from KMS setup and commit from the atomic tail.
- `malidp_hw.c` participates indirectly because hardware memory-write hooks complete workback jobs.

## Risks
- The commit function accepts `old_state` by name but the implementation reads current connector state; callers should treat it as the atomic commit hook rather than a pure old-state consumer.
- If writeback initialization is skipped because hardware lacks hooks, commit must tolerate absent connector state.

## Test/Build Signals
- Build catches missing implementation or signature drift.
- Runtime signal is whether writeback connector setup and atomic commit integrate without null-state failures.
