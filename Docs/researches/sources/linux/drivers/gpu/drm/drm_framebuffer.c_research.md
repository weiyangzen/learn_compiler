# Research: sources/linux/drivers/gpu/drm/drm_framebuffer.c

## Purpose
This file implements DRM framebuffer creation, validation, lookup, userspace ioctls, lifetime management, active-use removal, cleanup on file close, dirty flushing, and debugfs reporting. It is the core owner of `struct drm_framebuffer` publication and teardown semantics.

## Important APIs/Data Structures
- Creation and validation APIs include `drm_framebuffer_check_src_coords()`, `drm_mode_addfb()`, `drm_mode_addfb2()`, `drm_internal_framebuffer_create()`, and private `framebuffer_check()`.
- Removal and close APIs include `drm_mode_rmfb()`, `drm_mode_closefb_ioctl()`, `drm_fb_release()`, and `drm_framebuffer_remove()`.
- Query and dirty APIs include `drm_mode_getfb()`, `drm_mode_getfb2_ioctl()`, and `drm_mode_dirtyfb_ioctl()`.
- Lifetime APIs include `drm_framebuffer_init()`, `drm_framebuffer_lookup()`, `drm_framebuffer_unregister_private()`, `drm_framebuffer_cleanup()`, and `drm_framebuffer_free()`.
- Debug helpers include `drm_framebuffer_print_info()` and `drm_framebuffer_debugfs_init()`.
- Key structures are `struct drm_framebuffer`, `struct drm_mode_fb_cmd2`, `struct drm_mode_config`, `struct drm_format_info`, `struct drm_mode_rmfb_work`, GEM objects in `fb->obj[]`, and per-file `drm_file.fbs`.

## Control Flow
ADDFB converts legacy bpp/depth requests into a fourcc command and delegates to ADDFB2. ADDFB2 validates mode-setting support, framebuffer dimensions, flags, modifier support, global format support, driver-specific format info, per-plane handles, pitch, offsets, modifiers, and unused plane fields. It then calls `dev->mode_config.funcs->fb_create()`, returns the mode object id, and links the framebuffer into the calling file's framebuffer list so close can reap it.

GETFB and GETFB2 look up a framebuffer by id, fill metadata, and only return GEM handles to DRM masters or privileged callers. GETFB2 handles multi-plane framebuffers, duplicate plane objects, and deletes any newly created handles if later handle creation fails. DIRTYFB copies optional user clip rectangles, validates dirty flags, and forwards to `fb->funcs->dirty()`.

RMFB removes the framebuffer from the file-owned list, drops that ownership reference, and if other references remain schedules a stack work item to remove the framebuffer from active CRTC/plane usage before dropping the final reference. File close runs the same active-removal path for all remaining file-owned framebuffers.

Framebuffer initialization records handle references for attached GEM objects, assigns funcs and creator comm, allocates and registers a mode object id, links the framebuffer into the device list under `fb_lock`, and then publishes it. Cleanup reverses handle refs and device-list accounting. Active removal uses atomic state for atomic drivers, with an `-EINVAL` retry path that disables CRTCs for primary-plane removal, or legacy force-disable paths for non-atomic drivers.

## Dependencies
The implementation depends on DRM mode object IDR, KMS atomic and legacy modeset helpers, DRM auth/master checks, GEM handle APIs, fourcc format metadata, usercopy, debugfs, DRM file framebuffer lists, and driver `fb_create`, framebuffer `create_handle`, `dirty`, and `destroy` callbacks.

## Integration Points
Userspace reaches this file through DRM_IOCTL_MODE_ADDFB, ADDFB2, RMFB, CLOSEFB, GETFB, GETFB2, and DIRTYFB. Drivers integrate through `mode_config.funcs->fb_create()` and `struct drm_framebuffer_funcs`. The DRM file layer calls `drm_fb_release()` during close. Debugfs exposes current framebuffer metadata, and fbdev/client helpers create framebuffers that still use this lifetime machinery.

## Risks
Framebuffer publication is concurrent: after `drm_framebuffer_init()`, invariant fields must already be valid. GETFB and GETFB2 are unprivileged, so handle disclosure must remain restricted to masters or privileged processes. Modifier validation requires all planes to agree on one modifier and has special Samsung tile restrictions. RMFB has unavoidable races where userspace can remove a framebuffer while trying to use it again, potentially leaving active use with fb-id zero. Atomic active removal must handle deadlock backoff and CRTC-disable retry correctly.

## Test/Build Signals
Build signals include core DRM modeset support and debugfs when enabled. Test signals include valid and invalid ADDFB2 requests across single-plane, multi-plane, block, and modifier formats; GETFB handle gating for non-master callers; RMFB/CLOSEFB cleanup while planes still reference the framebuffer; DIRTYFB clip validation; file-close framebuffer reaping; GEM handle ref balance; and debugfs framebuffer output containing format, modifier, size, planes, pitches, offsets, and GEM info.
