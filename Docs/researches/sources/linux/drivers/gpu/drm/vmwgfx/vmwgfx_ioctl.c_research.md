# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_ioctl.c

## Purpose

`vmwgfx_ioctl.c` implements several vmwgfx UAPI ioctls outside the execbuf/fence/KMS-specific files. It reports device parameters and 3D capabilities, presents a surface to a framebuffer, and performs present readback into a buffer-backed framebuffer.

## Important APIs/data structures

- `vmw_getparam_ioctl()` handles `DRM_VMW_PARAM_*` queries for streams, 3D support, capabilities, FIFO version, memory limits, shader-model support, screen-target support, and PCI device ID.
- `vmw_get_cap_3d_ioctl()` copies the device 3D capability blob to userspace using vmwgfx devcaps helpers.
- `vmw_present_ioctl()` accepts a framebuffer ID, surface handle, destination coordinates, and clip rectangles, then calls `vmw_kms_present()`.
- `vmw_present_readback_ioctl()` accepts a framebuffer ID, clip rectangles, and optional fence-report pointer, then calls `vmw_kms_readback()` for BO-backed framebuffers.

## Control flow

Parameter queries switch on the requested enum and write the answer into the same ioctl argument. Some queries have side effects: `DRM_VMW_PARAM_MAX_MOB_MEMORY` marks the file as guest-backed-aware, and `DRM_VMW_PARAM_MAX_SURF_MEMORY` reports a reduced value for non-GB-aware clients on guest-backed devices.

3D capability queries validate padding and max size, compute the capability blob size for the caller's GB-awareness, allocate a vmalloc bounce buffer, copy device caps into it, clamp to the caller's max size, and copy to userspace.

Present ioctls copy clip rectangles from userspace, take the global modeset lock, look up the framebuffer, look up or validate the source surface when needed, and dispatch to KMS. `vmw_present_ioctl()` requires a valid surface handle and calls `vmw_kms_present()`. `vmw_present_readback_ioctl()` requires a buffer-backed framebuffer and calls `vmw_kms_readback()` with the optional fence-report pointer. Both paths release framebuffer and clip resources before returning.

## Dependencies

The file depends on `vmwgfx_drv.h`, `vmwgfx_devcaps.h`, and `vmwgfx_kms.h`. It uses DRM framebuffer lookup/put, global modeset locking, vmwgfx user-resource lookup, surface conversion, device capability helpers, overlay helpers, PCI device access, vmalloc/vfree, and userspace copy helpers.

## Integration points

- The getparam and get-cap ioctls are discovery paths used by userspace drivers to select legacy, guest-backed, DX, SM4/SM5, GL43, and display modes.
- Present/readback bridge legacy vmwgfx UAPI calls into KMS helpers implemented in `vmwgfx_kms.c` and display-unit-specific files.
- Surface handles are resolved through the vmwgfx resource/TTM object-file infrastructure.
- Fence reports from readback are produced through KMS validation finish and fence helpers.

## Risks

Capability reporting is ABI-sensitive; changing values or GB-awareness side effects can break userspace feature negotiation. Present and readback rely on clip-count multiplication and userspace copy sizing, so large `num_clips` values and invalid pointers are important error cases. The global modeset lock protects framebuffer/display state but increases deadlock sensitivity. Readback rejects surface-backed framebuffers; loosening that would require additional synchronization and copy paths.

## Test/build signals

Build signals include UAPI structure compatibility and availability of devcaps/KMS helpers. Runtime signals include correct `DRM_VMW_GET_PARAM` values across device capability combinations, successful capped 3D capability copies, present with valid clip rectangles and surface handles, readback with BO-backed framebuffers and fence reports, and expected errors for invalid framebuffer IDs, null clip pointers with nonzero clips, invalid surfaces, and surface-backed readback.
