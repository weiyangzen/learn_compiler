# Research: sources/linux/drivers/gpu/drm/arm/malidp_planes.c

## Purpose
Implements Mali-DP display-engine plane creation, validation, custom plane state, format/modifier support, MMU prefetch decisions, AFBC setup, color encoding, register programming, and plane disable.

## Important APIs/Data Structures
- `struct malidp_plane` and `struct malidp_plane_state` hold hardware layer and per-state programming data.
- `malidp_format_mod_supported()` validates linear and Arm AFBC modifiers against format and hardware constraints.
- `malidp_de_plane_check()` validates plane state, format ID, rotation, pitch, scaling eligibility, rotation memory, and MMU prefetch.
- `malidp_de_plane_update()` programs layer format, control, size, offsets, base addresses, AFBC, YUV conversion, MMU, and queued CRTC registers.
- `malidp_de_planes_init()` creates primary/overlay planes from hardware layer descriptors.

## Control Flow
Plane reset/duplicate/destroy manage extended plane state. Modifier validation runs through DRM format-mod callbacks and framebuffer creation paths. Atomic plane check first uses DRM helper checks, then determines whether the scaling engine is needed, validates format/modifier compatibility, calculates rotation memory, records internal format and plane count, and selects MMU prefetch parameters. Atomic update writes layer registers and queues CRTC register changes for active atomic flush; disable clears layer enable state.

## Dependencies
- DRM atomic, plane, framebuffer, blending, GEM DMA, and modifier APIs.
- Linux IOMMU and platform device APIs for prefetch page-size decisions.
- Mali-DP hardware tables, register constants, and driver-private CRTC state.

## Integration Points
- CRTC atomic check consumes `scaled_planes_mask` and `rotmem_size` prepared here.
- CRTC atomic flush applies register queues used by plane update.
- Format helper functions and modifier list come from `malidp_hw.c`.
- `malidp_de_planes_init()` is called from `malidp_crtc_init()`.

## Risks
- AFBC and linear-only restrictions differ by format; errors can expose unsupported scanout to userspace.
- MMU prefetch uses heuristics based on scatterlist sizes and IOMMU page-size bitmap.
- Scaling is deferred into CRTC checks, so plane and CRTC state must remain synchronized.
- Rotation and compression memory estimates are hardware-specific and can reject otherwise valid-looking commits.

## Test/Build Signals
- Build signal is successful compilation with Mali-DP plane helpers and DRM modifier support.
- Runtime signals include atomic state print fields, accepted/rejected AFBC modifiers, correct scaling rejection for unsupported layers, stable rotated scanout, and absence of underrun/MMU errors.
