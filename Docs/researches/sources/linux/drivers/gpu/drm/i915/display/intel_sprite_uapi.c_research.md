# Research: sources/linux/drivers/gpu/drm/i915/display/intel_sprite_uapi.c

## Purpose
Implements the legacy userspace ioctl for setting sprite color-key state. It validates userspace flags, finds the target overlay plane, updates atomic plane state, and handles the SKL+ rule where destination color keying is programmed on the primary plane rather than the sprite plane.

## Important APIs/Data Structures
- `intel_sprite_set_colorkey_ioctl()` is the exported ioctl entry point.
- `intel_plane_set_ckey()` copies `struct drm_intel_sprite_colorkey` into `intel_plane_state.ckey` with plane-generation policy adjustments.
- `has_dst_key_in_primary_plane()` currently returns true for display version 9 and newer.
- Uses DRM atomic state, `drm_modeset_acquire_ctx`, `drm_atomic_get_plane_state()`, and `drm_atomic_commit()`.

## Control Flow
The ioctl strips the no-op flag, rejects unsupported or mutually exclusive source/destination color-key flags, rejects destination keying on VLV/CHV, and ensures the target object is an overlay plane. On SKL+ it additionally rejects destination keying from plane 3 or later because only plane 2 can key against plane 1.

It then creates an internal atomic state and loops through normal DRM deadlock backoff handling. The target plane state receives the requested key. On platforms where destination keying belongs to the primary plane, it also obtains the primary plane state for the same pipe and applies the adjusted key there. The atomic commit publishes both changes together.

## Dependencies
- DRM core plane lookup and atomic state helpers.
- Local display structures and helpers from `intel_crtc.h`, `intel_display_core.h`, and `intel_display_types.h`.
- UAPI flag definitions from the i915 DRM headers through the included display state types.

## Integration Points
- Consumed by the i915 ioctl dispatch layer to implement legacy sprite color-key ioctls.
- Writes `intel_plane_state.ckey`, which `intel_sprite.c` consumes when building control words and key registers.
- Coordinates with primary plane state on SKL+ so destination keying is applied at the hardware plane that owns the feature.

## Risks
- Incorrect plane selection can expose color-key state on unsupported planes or silently fail to program the primary plane needed for SKL+ destination keying.
- The function mutates `set->flags` in the ioctl payload by clearing `I915_SET_COLORKEY_NONE`; callers should not rely on the original in-kernel copy after entry.
- Atomic deadlock handling must clear and retry state correctly, or modeset lock contention can leak state or fail spuriously.
- Rejecting only overlay planes is intentional for the UAPI, but destination keying side effects reach primary plane state on newer platforms.

## Test/Build Signals
- Build failures surface as ioctl prototype or atomic helper type mismatches.
- Runtime tests should exercise invalid flags, source plus destination rejection, non-overlay plane lookup, VLV/CHV destination-key rejection, SKL+ plane-3 rejection, deadlock retry, and successful source/destination key commits.
- Visual tests can confirm source keying on sprites and destination keying against the primary plane.
