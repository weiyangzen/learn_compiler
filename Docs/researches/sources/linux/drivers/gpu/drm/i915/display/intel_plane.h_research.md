# Research: sources/linux/drivers/gpu/drm/i915/display/intel_plane.h

## Purpose
`intel_plane.h` declares the shared plane-management interface for i915 display code. It exposes helpers for plane lookup, state lifetime, common atomic checks, framebuffer-rate calculations, update dispatch, async flip support, clipping/source validation, helper registration, and atomic-state expansion.

## Important APIs and Data Structures
- Forward declarations cover DRM and i915 types such as `struct drm_plane`, `struct drm_format_info`, `struct drm_rect`, `struct intel_plane`, `struct intel_plane_state`, `struct intel_crtc_state`, `struct intel_atomic_state`, and `struct intel_dsb`.
- State lifecycle APIs are `intel_plane_alloc()`, `intel_plane_free()`, `intel_plane_destroy()`, `intel_plane_duplicate_state()`, and `intel_plane_destroy_state()`.
- Validation APIs include `intel_plane_atomic_check()`, `intel_plane_atomic_check_with_state()`, `intel_plane_check_clipping()`, `intel_plane_check_src_coordinates()`, and `intel_plane_set_invisible()`.
- Commit APIs include `intel_plane_update_noarm()`, `intel_plane_update_arm()`, `intel_plane_disable_arm()`, `intel_plane_async_flip()`, `intel_crtc_planes_update_noarm()`, and `intel_crtc_planes_update_arm()`.
- Utility APIs include `intel_crtc_get_plane()`, `intel_plane_can_async_flip()`, `intel_plane_format_mod_supported_async()`, `intel_adjusted_rate()`, `intel_plane_pixel_rate()`, `intel_plane_data_rate()`, `intel_plane_needs_physical()`, `intel_plane_init_cursor_vblank_work()`, and `intel_plane_add_affected()`.

## Control Flow
Callers use this header to route plane operations through common code. Plane-specific implementation files allocate a plane, configure hardware callbacks, and call `intel_plane_helper_add()`. Atomic check code enters through `intel_plane_atomic_check()` or the lower-level `intel_plane_atomic_check_with_state()`, then commit code uses the CRTC update helpers to emit no-arm and arm register writes. State-copy helpers let joiner and planar-YUV code keep hardware state separate from DRM UAPI state.

## Dependencies
The header includes only `<linux/types.h>` and relies on forward declarations to avoid pulling large DRM/i915 headers into every includer. It depends on `enum plane_id` and i915 display types being defined by consumers before use where complete types are needed.

## Integration Points
- Primary, cursor, and universal plane implementation files include this header to reuse common allocation, check, and commit code.
- Atomic modeset and CRTC commit code include it for plane check and update sequencing.
- Watermark, bandwidth, and CDCLK code use the pixel/data-rate helpers declared here.
- DRM plane function tables point at the lifecycle functions declared here.

## Risks
Because this header intentionally forward-declares most types, function signatures must stay aligned with the real definitions in display type headers. The split between UAPI state and hardware state is exposed by the copy helpers; callers must pass the correct CRTC, especially for joiner secondary pipes. Async format support requires both generic modifier support and Intel-specific restrictions, so bypassing `intel_plane_format_mod_supported_async()` can over-advertise unsupported flips.

## Test and Build Signals
Build failures in plane implementation files, atomic commit code, or DRM plane function tables are the primary signal for signature drift. Runtime validation is indirect through the `.c` implementation: plane atomic checks, async flips, NV12 linking, framebuffer pinning, and CRTC update sequencing should continue to exercise the declared API.
