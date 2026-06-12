# Research: sources/linux/include/uapi/drm/exynos_drm.h

## Purpose

`exynos_drm.h` defines Samsung Exynos DRM driver-specific UAPI for GEM buffer management, virtual display connection, G2D command submission, and IPP v2 image post-processing. It supplements generic DRM/KMS ioctls with Exynos memory and image-processing operations.

## Important APIs/Data Structures

- GEM structs are `drm_exynos_gem_create`, `drm_exynos_gem_map`, and `drm_exynos_gem_info`.
- GEM memory flags in `enum e_drm_exynos_gem_mem_type` select contiguous/non-contiguous memory and cache policy (`NONCACHABLE`, `CACHABLE`, `WC`) with `EXYNOS_BO_MASK`.
- `drm_exynos_vidi_connection` controls virtual display connection and optional EDID data.
- G2D structs include `drm_exynos_g2d_get_ver`, `drm_exynos_g2d_cmd`, `drm_exynos_g2d_userptr`, `drm_exynos_g2d_set_cmdlist`, and `drm_exynos_g2d_exec`; event modes are described by `drm_exynos_g2d_event_type`.
- IPP discovery uses `drm_exynos_ioctl_ipp_get_res`, `drm_exynos_ioctl_ipp_get_caps`, `drm_exynos_ipp_format`, `drm_exynos_ioctl_ipp_get_limits`, and limit structs.
- IPP task chunks are `drm_exynos_ipp_task_buffer`, `drm_exynos_ipp_task_rect`, `drm_exynos_ipp_task_transform`, and `drm_exynos_ipp_task_alpha`.
- `drm_exynos_ioctl_ipp_commit` submits an array of IPP task chunks with flags for event, test-only, and nonblocking behavior.
- Public ioctls include GEM, VIDI, G2D, and IPP command ranges under `DRM_COMMAND_BASE`.
- Exynos-specific event payloads are `drm_exynos_g2d_event` and `drm_exynos_ipp_event`.

## Control Flow

For GEM, userspace creates a buffer, maps it by requesting a fake mmap offset, and can query final flags and size. For G2D, userspace queries the engine version, submits command lists and command buffers, then executes them synchronously or asynchronously with optional event delivery. For IPP, userspace enumerates IPP modules, queries capabilities and supported formats, fetches limits for a selected format and source/destination role, builds a parameter array of typed task chunks, and commits the task. Test-only commits validate parameters without running hardware.

## Dependencies

The header includes `drm.h` for ioctl macros, `struct drm_event`, and fixed-width UAPI types. IPP buffer descriptions reuse generic DRM concepts from `drm_fourcc.h` and `drm_mode.h`: FourCC formats, modifiers, GEM handles, pitches, offsets, and rotation/reflection flags.

## Integration Points

- Generic KMS framebuffers and Exynos GEM handles can feed IPP task buffers.
- G2D and IPP asynchronous modes integrate with DRM event reads through Exynos-specific event type IDs.
- VIDI integration lets userspace provide connection state and EDID-like data for a virtual display driver.
- IPP format/modifier fields are intended to match DRM framebuffer format definitions for conversion, scaling, cropping, and rotation workflows.

## Risks

- `drm_exynos_g2d_userptr` uses `unsigned long`, which is less compat-friendly than fixed-width `__u64`; 32-bit/64-bit ABI handling is important.
- Reserved ioctl number gaps must remain reserved to avoid reviving obsolete meanings accidentally.
- IPP task arrays are untyped byte streams of multiple struct variants; each chunk must validate its `id`, type bits, size, and ordering.
- Format/modifier and AddFB2-like buffer fields must be interpreted consistently with generic DRM layout rules.
- Event flags require userspace to drain DRM events and handle timestamps/sequence fields correctly.
- Memory flag combinations outside `EXYNOS_BO_MASK` should be rejected to prevent accidental ABI growth.

## Test/Build Signals

- Build tests should cover C and C++ inclusion plus compat layout for GEM, G2D, and IPP structs.
- GEM tests should validate size alignment, cache flags, mmap offset lookup, and info round-trips.
- G2D tests should cover version query, command-list submission, userptr buffers, async execution, and event payload decoding.
- IPP tests should cover resource enumeration, capability and limit two-call queries, format/modifier combinations, test-only commits, event/nonblock flags, invalid task chunks, and rotation/reflection handling.
