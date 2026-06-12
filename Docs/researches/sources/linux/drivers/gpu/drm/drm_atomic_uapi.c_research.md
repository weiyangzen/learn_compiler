# Research: sources/linux/drivers/gpu/drm/drm_atomic_uapi.c

## Purpose
`drm_atomic_uapi.c` is the marshalling layer between userspace DRM atomic properties and kernel atomic state. It implements property set/get dispatch for CRTCs, planes, connectors, and color operations, the main atomic ioctl, explicit fencing setup, page-flip event preparation, and a legacy DPMS-to-atomic connector path.

## Important APIs/Data Structures
- `drm_atomic_set_mode_for_crtc()` and `drm_atomic_set_mode_prop_for_crtc()` update CRTC mode blobs and the `enable` bit.
- `drm_atomic_set_crtc_for_plane()`, `drm_atomic_set_fb_for_plane()`, `drm_atomic_set_colorop_for_plane()`, and `drm_atomic_set_crtc_for_connector()` update state links and CRTC masks with the required references and state acquisition.
- Per-object property handlers translate UAPI property values into `struct drm_crtc_state`, `struct drm_plane_state`, `struct drm_connector_state`, and `struct drm_colorop_state`.
- `drm_atomic_set_property()` validates property values, gets the relevant atomic state object, applies async-flip restrictions, and dispatches to the per-object setter.
- `drm_atomic_get_property()` reads current live state while requiring the appropriate modeset locks.
- `struct drm_out_fence_state`, `prepare_signaling()`, and `complete_signaling()` manage OUT_FENCE_PTR file descriptors and page-flip events.
- `drm_mode_atomic_ioctl()` is the top-level `DRM_IOCTL_MODE_ATOMIC` implementation.

## Control Flow
The ioctl rejects devices without `DRIVER_ATOMIC`, files without the atomic client cap, invalid flags, reserved fields, unsupported async flips, and test-only requests that also ask for flip events. It allocates an atomic state, initializes an interruptible modeset acquire context, sets `allow_modeset` from `DRM_MODE_ATOMIC_ALLOW_MODESET`, and copies each object/property/value triplet from userspace. Each property is found on the mode object and applied through `drm_atomic_set_property()`.

After properties are applied, `prepare_signaling()` creates CRTC vblank events for page-flip events or out fences, reserves events when userspace requested an event, creates sync files for CRTC out fences, and handles writeback connector out fences. Test-only requests run `drm_atomic_check_only()`, nonblocking requests run `drm_atomic_nonblocking_commit()`, and blocking requests run `drm_atomic_commit()`. `complete_signaling()` installs file descriptors on success; on failure it cancels events, closes unused sync-file resources, restores out-fence user pointers to `-1`, and frees temporary state. `-EDEADLK` clears the atomic state, backs off locks, and retries.

## Dependencies
This file uses DRM atomic core, atomic helper declarations, framebuffer lookup/reference management, writeback, vblank event/fence creation, colorop support, sync files, Linux user-copy helpers, fd allocation/installation, and `dma_fence`. It also includes `drm_crtc_internal.h` for internal CRTC and mode-object helpers.

## Integration Points
The file is the UAPI entry point for compositors and display servers using atomic modesetting. It integrates with property creation in other DRM core files, including blend and color management properties, and with driver-specific `atomic_set_property`/`atomic_get_property` callbacks for unknown core properties. The state it builds is validated and committed by `drm_atomic_helper.c` or a driver-specific atomic implementation. Explicit fencing integrates with CRTC events and writeback jobs rather than driver-private fence plumbing.

## Risks
User pointer handling must either install valid out-fence fds or reliably reset userspace-visible pointers to `-1` on failure. Async flips intentionally allow only no-op changes plus framebuffer, in-fence, and damage updates unless a non-primary plane driver check approves the change. Blob-backed properties must enforce expected sizes and element alignment to avoid invalid color, mode, HDR, or damage data. Link-status, content-protection, and DPMS properties have special rules that differ from simple assignment. The retry path after `-EDEADLK` depends on clearing transient state and replaying userspace properties safely.

## Test/Build Signals
Useful signals include successful atomic ioctl compilation with colorop and writeback support, userspace atomic commits with modeset and plane-only updates, TEST_ONLY commits, NONBLOCK commits, async page flips, page-flip events, CRTC OUT_FENCE_PTR, writeback out fences, invalid blob-size rejection, invalid object/property IDs, permission failure for inaccessible FB/CRTC/colorop IDs, and deadlock-backoff retry coverage.
