# Research: sources/linux/include/uapi/drm/drm_mode.h

## Purpose

`drm_mode.h` defines the core DRM/KMS modesetting UAPI: display modes, CRTCs, planes, encoders, connectors, properties, framebuffers, page flips, dumb buffers, atomic commits, format modifier blobs, leases, color metadata, and helper color packing macros. It is the primary structure contract between KMS userspace and DRM display drivers.

## Important APIs/Data Structures

- Mode and flag constants include `DRM_MODE_TYPE_*`, `DRM_MODE_FLAG_*`, DPMS states, scaling, dithering, dirty tracking, link status, rotation/reflection, content protection, connector types, encoder types, and object type identifiers.
- Resource discovery structs include `drm_mode_card_res`, `drm_mode_get_connector`, `drm_mode_get_encoder`, `drm_mode_get_plane`, and `drm_mode_get_plane_res`.
- Display programming structs include `drm_mode_modeinfo`, `drm_mode_crtc`, `drm_mode_set_plane`, `drm_mode_cursor`, `drm_mode_cursor2`, and `drm_mode_crtc_lut`.
- Property and blob structs include `drm_mode_get_property`, `drm_mode_property_enum`, `drm_mode_obj_get_properties`, `drm_mode_obj_set_property`, `drm_mode_get_blob`, `drm_mode_create_blob`, and `drm_mode_destroy_blob`.
- Framebuffer structs include legacy `drm_mode_fb_cmd`, modern `drm_mode_fb_cmd2`, dirty region updates via `drm_mode_fb_dirty_cmd`, and close-only ownership release via `drm_mode_closefb`.
- Synchronization and update structs include `drm_mode_crtc_page_flip`, `drm_mode_crtc_page_flip_target`, and `drm_mode_atomic`.
- Allocation helpers include `drm_mode_create_dumb`, `drm_mode_map_dumb`, and `drm_mode_destroy_dumb`.
- Color and HDR structs include `drm_color_ctm`, `drm_color_ctm_3x4`, `drm_color_lut`, `drm_color_lut32`, `drm_colorop_type`, 1D/3D LUT interpolation enums, `drm_plane_size_hint`, `hdr_metadata_infoframe`, and `hdr_output_metadata`.
- Modifier advertisement uses `drm_format_modifier_blob` and `drm_format_modifier`.
- Leasing uses `drm_mode_create_lease`, `drm_mode_list_lessees`, `drm_mode_get_lease`, and `drm_mode_revoke_lease`.
- `DRM_ARGB64_*` macros pack and unpack 16-bit ARGB channels, including lower-bit-depth conversion helpers.

## Control Flow

Most structs implement two-call enumeration patterns. Userspace first passes zero counts or null pointers to get element counts, allocates arrays, then repeats the ioctl to fetch data. Connector and property enumeration are explicitly racy across hotplug/property changes, so userspace is expected to retry until counts stabilize.

The normal KMS workflow is: discover resources, fetch connectors/modes/properties, create or import buffers, create framebuffers with `drm_mode_fb_cmd2`, set CRTCs/planes/cursors or build an atomic property list, submit page flips or atomic commits, and optionally wait for events. Atomic commits use parallel arrays of object IDs, property counts, property IDs, and values; flags decide whether the commit is test-only, nonblocking, allows modesets, or emits page-flip events.

## Dependencies

The header includes `<linux/bits.h>`, `<linux/const.h>`, and `drm.h`. It depends on fixed-width Linux UAPI types, `__GENMASK`, and kernel-compatible arithmetic macros used by the ARGB64 helpers. It references format constants and modifiers defined in `drm_fourcc.h` through documentation and field semantics without including that header directly.

## Integration Points

- Generic DRM ioctls use these structs for mode resource discovery, connector probing, plane setup, property introspection, framebuffer creation, dumb-buffer allocation, atomic commits, page flips, and leases.
- `drm_fourcc.h` integrates through `drm_mode_fb_cmd2.pixel_format`, `modifier[]`, and `drm_format_modifier_blob` plane properties.
- Event delivery integrates with `drm_event_vblank` and other DRM event records from `drm.h` when page-flip or IP-specific event flags are requested.
- Compositors, display servers, test tools, and direct-KMS applications use the property/object model as the stable interface to driver-specific display features.
- Driver-specific headers reuse KMS concepts such as `DRM_MODE_ROTATE_*`, `DRM_MODE_REFLECT_*`, and `DRM_FORMAT_*` when exposing image-processing or accelerator paths.

## Risks

- Mode flag bits are ABI-compatible with xrandr definitions for the low bits; adding or changing flags can break existing userspace expectations.
- User pointer fields are `__u64` for 32/64 compatibility; treating them as native pointers in shared structs would break compat ABI.
- Count-and-pointer enumeration can race with hotplug; callers that do not retry may see empty or truncated arrays.
- `drm_mode_fb_cmd2` requires unused plane entries to be zero, but zero is valid for offsets and linear modifiers, so plane usage must be inferred from format semantics and handles.
- Atomic commits without `DRM_MODE_ATOMIC_ALLOW_MODESET` may fail for updates that require visible modeset behavior; callers must test or handle `EINVAL`.
- Dumb buffers are linear, simple scanout allocations; using them for tiled, compressed, or multi-planar layouts is outside their documented contract.

## Test/Build Signals

- Build checks should include userspace compilation on 32-bit and 64-bit targets to validate struct layout, padding, and pointer-width neutrality.
- KMS tests should cover resource enumeration retries, connector force-probing, property/blob discovery, `ADDFB2` with modifiers, page flips with events and target sequence flags, and atomic test-only/nonblocking/modeset combinations.
- Dumb-buffer tests should validate returned handle, pitch, size, mmap offset, and destruction for common color modes.
- Color and HDR tests should validate blob sizes and fixed-point encodings for CTM, LUT, metadata, and ARGB64 packing/unpacking helpers.
