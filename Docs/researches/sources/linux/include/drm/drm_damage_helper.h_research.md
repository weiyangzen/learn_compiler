# Research: sources/linux/include/drm/drm_damage_helper.h

## Purpose
`drm_damage_helper.h` declares helpers for tracking and iterating framebuffer damage in atomic plane updates. It lets drivers update only changed rectangles when userspace supplies damage clips, while still falling back to full-plane updates when needed.

## Important APIs/Data Structures
`struct drm_atomic_helper_damage_iter` stores the clipped plane source rectangle, damage clip pointer/count, current index, and a `full_update` flag. `drm_atomic_for_each_plane_damage()` wraps `drm_atomic_helper_damage_iter_next()`. Public helpers include `drm_atomic_helper_check_plane_damage()`, `drm_atomic_helper_dirtyfb()`, `drm_atomic_helper_damage_iter_init()`, `drm_atomic_helper_damage_iter_next()`, and `drm_atomic_helper_damage_merged()`.

## Control Flow
Atomic check code calls `drm_atomic_helper_check_plane_damage()` to validate or normalize plane damage. Update code initializes an iterator with old and new plane state, then loops with `drm_atomic_for_each_plane_damage()` to receive clipped rectangles in framebuffer coordinates. Dirty framebuffer IOCTL handling can delegate to `drm_atomic_helper_dirtyfb()`.

## Dependencies
The header includes `drm_atomic_helper.h`, which supplies atomic plane state and rectangle types. It depends on framebuffer, file, plane state, clip rectangle, and `drm_rect` concepts from the DRM KMS stack.

## Integration Points
It integrates with plane helper callbacks, framebuffer dirty callbacks, userspace damage blobs, and shadow-buffer or CPU copy paths that need a list of regions to update.

## Risks
Damage rectangles must be clipped to the plane source correctly or drivers can read out of bounds or miss visible updates. If damage is absent, the iterator reports a full update, so drivers must not assume no damage means no work. Old/new plane-state mismatches can force conservative full updates.

## Test/Build Signals
Useful tests include atomic commits with partial damage, no damage, offscreen source rectangles, plane movement, framebuffer replacement, and dirtyfb IOCTL paths. Build checks verify the helper is only used with available atomic helper types.
