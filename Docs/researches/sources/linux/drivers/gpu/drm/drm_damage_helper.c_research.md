# Research: sources/linux/drivers/gpu/drm/drm_damage_helper.c

## Purpose
`drm_damage_helper.c` provides DRM atomic helpers for framebuffer damage tracking. It converts dirtyfb clips into atomic damage blobs, discards damage when a full modeset is required, iterates clipped damage regions, and merges damage into a single rectangle.

## Important APIs/Data Structures
- `drm_atomic_helper_check_plane_damage()` clears `fb_damage_clips` when the associated CRTC needs a modeset.
- `drm_atomic_helper_dirtyfb()` implements framebuffer `dirty` callbacks using atomic plane state damage.
- `drm_atomic_helper_damage_iter_init()` and `drm_atomic_helper_damage_iter_next()` provide `struct drm_atomic_helper_damage_iter` traversal.
- `drm_atomic_helper_damage_merged()` collapses all valid clips into one `struct drm_rect`.
- `struct drm_clip_rect`, `struct drm_mode_rect`, `struct drm_plane_state`, and property blobs are central data shapes.

## Control Flow
Dirtyfb handling allocates an atomic state, optionally converts user clips to mode rectangles, creates a damage blob, then walks all planes using the framebuffer and replaces each plane state's `fb_damage_clips`. It commits atomically and retries after `-EDEADLK` with modeset backoff. Damage iteration initializes from plane state, rounds 16.16 source coordinates outward to integer pixels, selects full update when damage is absent/ignored/source-changed, and otherwise returns clips intersected with the plane source.

## Dependencies
The file depends on DRM atomic state management, modeset locking, framebuffer helpers, property blobs, and rectangle helpers. It exports all public helpers with `EXPORT_SYMBOL`.

## Integration Points
Framebuffer drivers can wire `drm_atomic_helper_dirtyfb()` into `drm_framebuffer_funcs.dirty`. Atomic drivers can call the check helper during atomic validation and use the iterator during plane update programming to limit uploads or flushes.

## Risks
Dirtyfb is blocking and intentionally rate-limits callers; drivers expecting asynchronous behavior must account for that. Damage is discarded for modesets and source-coordinate changes, producing full updates. Callers must have already validated/clipped plane state, as the iterator assumes source rectangles are sane. Annotated copy clips halve `num_clips`, so malformed odd clip counts could surprise callers unless ioctl validation catches them earlier.

## Test/Build Signals
Tests should cover no-clip full updates, clipped partial updates, source changes, invisible planes, `DRM_MODE_FB_DIRTY_ANNOTATE_COPY`, `-EDEADLK` retry handling, and merged rectangle output.
