# Research: sources/linux/drivers/gpu/drm/drm_plane.c

## Purpose

This file implements DRM plane core object creation, registration, cleanup, legacy plane/cursor/page-flip ioctls, format/modifier publication, format validation, framebuffer damage helpers, and standard plane properties. Planes represent scanout image sources attached to CRTCs and are the core unit for primary, cursor, and overlay composition.

## Important APIs/Data Structures

Major exported APIs include `drm_universal_plane_init()`, `__drmm_universal_plane_alloc()`, `__drm_universal_plane_alloc()`, `drm_plane_cleanup()`, `drm_plane_from_index()`, `drm_plane_force_disable()`, `drm_mode_plane_set_obj_prop()`, `drm_plane_has_format()`, `drm_any_plane_has_format()`, `drm_plane_enable_fb_damage_clips()`, `drm_plane_get_damage_clips_count()`, `drm_plane_get_damage_clips()`, `drm_plane_create_scaling_filter_property()`, `drm_plane_add_size_hints_property()`, and `drm_plane_create_color_pipeline_property()`.

Internal ioctl entry points include `drm_mode_getplane_res()`, `drm_mode_getplane()`, `drm_mode_setplane()`, `drm_mode_cursor_ioctl()`, `drm_mode_cursor2_ioctl()`, and `drm_mode_page_flip_ioctl()`. Registration helpers `drm_plane_register_all()` and `drm_plane_unregister_all()` call optional driver late/early callbacks.

Key structures are `struct drm_plane`, `struct drm_plane_state`, `struct drm_plane_funcs`, `struct drm_framebuffer`, `struct drm_crtc`, `struct drm_property_blob`, `struct drm_format_modifier_blob`, `struct drm_mode_set_plane`, and `struct drm_pending_vblank_event`.

## Control Flow

Plane initialization flows through `__drm_universal_plane_init()`. It validates plane index and format-count limits, registers a DRM mode object, initializes the modeset lock, allocates format and modifier arrays, chooses default linear modifiers unless framebuffer modifiers are globally unsupported, creates a plane name, records type and possible CRTCs, appends the plane to `mode_config.plane_list`, attaches the immutable type property, attaches standard atomic properties when applicable, creates hotspot properties for cursor-hotspot drivers, and publishes IN_FORMATS/IN_FORMATS_ASYNC blobs when modifiers are available.

Allocation wrappers either let drivers embed and destroy planes manually, allocate a kzalloc container, or use DRM managed allocation with `drmm_add_action_or_reset()`. Cleanup tears down the lock, frees format/modifier/name memory, unregisters the mode object, removes the plane from the device list, destroys atomic state if present, and zeroes the plane structure.

Format publication uses `create_in_format_blob()` to create a `drm_format_modifier_blob` with aligned format and modifier sections. Each modifier records a bitmask of supported formats as determined by optional driver `format_mod_supported()` callbacks.

Legacy plane setting starts in `drm_mode_setplane()`, which resolves the plane, framebuffer, and CRTC IDs under the caller's lease. `setplane_internal()` takes all modeset locks and dispatches to either `__setplane_internal()` for non-atomic drivers or `__setplane_atomic()` for atomic drivers using legacy update hooks. Shared validation in `__setplane_check()` verifies possible CRTC masks, format/modifier support, coordinate overflow, and framebuffer source bounds.

Legacy cursor ioctls route through `drm_mode_cursor_common()`. If a universal cursor plane exists, `drm_mode_cursor_universal()` wraps cursor BO handles in internal framebuffers, updates hotspot state where present, and uses the plane update path. Without a universal cursor plane, it calls legacy CRTC cursor callbacks.

Legacy page flip ioctl validates flags, target vblank semantics, async support, CRTC/primary-plane lease access, current framebuffer presence, new framebuffer lookup, viewport/source compatibility, and fourcc format stability. It reserves an event when requested, calls driver `page_flip_target()` or `page_flip()`, updates legacy plane framebuffer references for non-atomic state, and handles vblank reference cleanup on errors.

Damage and property helpers attach standard blob or enum properties for framebuffer damage clips, scaling filter, cursor size hints, and color pipeline selection. Damage accessors return clip counts and raw `drm_mode_rect` arrays from plane state blobs.

## Dependencies

The file depends on Linux user-copy helpers, allocation helpers, and integer limits. DRM dependencies include mode object/property infrastructure, leases, framebuffer lookup and validation, modeset locks/backoff macros, atomic-mode detection, vblank/event reservation, fourcc/modifier metadata, managed allocation, and internal CRTC ioctl declarations.

Driver behavior is callback-driven through `struct drm_plane_funcs` and CRTC callbacks for legacy cursor/page-flip paths. Atomic drivers still interact with some legacy wrappers through `update_plane()` and `disable_plane()` compatibility hooks.

## Integration Points

KMS drivers create primary, cursor, and overlay planes through this file before CRTC initialization and device registration. Userspace discovers planes via getplane resources, inspects formats and modifiers through plane properties, updates planes through legacy or atomic uAPI, and receives page-flip completion events.

The file is closely integrated with framebuffer lifetime management. Successful legacy updates take framebuffer references for newly attached framebuffers and drop `old_fb` references after driver callbacks complete. Cursor and page-flip paths also coordinate with leases and event reservation.

## Risks

Plane indices are limited to 32 because many masks are 32-bit. Format counts are limited to 64 because modifier blobs encode formats in a `u64` bitmask. Drivers exceeding either limit must change core assumptions.

Legacy and atomic interactions are delicate. Atomic drivers using legacy cursor or async tricks still depend on `__setplane_check()`, while the file warns that some helpers are unsuitable for atomic drivers. Mixing explicit plane use with legacy CRTC/cursor/page-flip ioctls can confuse userspace and driver state.

Reference handling around `plane->old_fb`, event reservation, and driver page-flip failures is sensitive. Drivers must follow callback contracts so the core drops old and new framebuffer references exactly once. Page flips forbid fourcc changes but leave deeper modifier and hardware validation to atomic checks or driver callbacks.

Property blobs and modifier bitmasks are userspace ABI. Incorrect `format_mod_supported()` callbacks or missing damage-property enablement can mislead compositors. `drm_plane_get_damage_clips()` warns if drivers read damage clips without attaching the property.

## Test/Build Signals

Build signals include successful compilation of legacy and atomic KMS configurations, availability of exported plane symbols, and no warnings from missing required atomic state hooks when atomic modeset is used.

Runtime signals include correct `/dev/dri` plane enumeration under universal-plane capability rules, IN_FORMATS blobs matching driver support, successful setplane/cursor/page-flip ioctls for valid leased objects, proper `-EINVAL`/`-ENOENT`/`-EACCES` failures for invalid requests, page-flip events delivered or canceled correctly, and no framebuffer reference leaks after plane cleanup or forced disable.
