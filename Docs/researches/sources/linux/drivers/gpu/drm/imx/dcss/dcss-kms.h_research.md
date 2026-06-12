# Research: sources/linux/drivers/gpu/drm/imx/dcss/dcss-kms.h

## Purpose
`dcss-kms.h` declares the local KMS data structures shared across DCSS KMS, CRTC, and plane implementation files. It is the internal contract for the embedded DRM device, DCSS CRTC wrapper, and DCSS plane wrapper.

## Important APIs/Data Structures
`struct dcss_plane` embeds `struct drm_plane` and records the DCSS channel number. `struct dcss_crtc` embeds `struct drm_crtc`, keeps a CRTC state pointer, owns up to three DCSS planes, stores an IRQ number, and tracks whether context-load kick IRQ disabling is deferred. `struct dcss_kms_dev` embeds `struct drm_device`, `struct dcss_crtc`, `struct drm_encoder`, and a connector pointer. The header declares KMS attach/detach/shutdown functions, CRTC init/deinit functions, and `dcss_plane_init()`.

## Control Flow
This header has no executable control flow, but it defines ownership boundaries: `dcss_kms_attach()` allocates `struct dcss_kms_dev`; `dcss_crtc_init()` populates `struct dcss_crtc` and its planes; `dcss_plane_init()` returns `struct dcss_plane` instances whose `ch_num` drives channel-indexed hardware programming.

## Dependencies
The header includes `drm/drm_encoder.h` for encoder declarations and indirectly expects DRM plane, CRTC, connector, and device types from including C files. It uses `enum drm_plane_type`, so any translation unit including it must have DRM plane type visibility through included DRM headers.

## Integration Points
This is the glue between `dcss-kms.c`, `dcss-plane.c`, and the CRTC implementation. `drm->dev_private` points to `struct dcss_dev`, while these wrapper structs keep KMS-facing state close to DRM objects. The `plane[3]` array mirrors the three DCSS hardware channels used by DTG, scaler, and DPR code.

## Risks
The API assumes a fixed three-plane/three-channel topology. There are no helpers for validating channel indexes or ownership, so callers must preserve `zpos` and channel mapping. The exposed `state` pointer in `struct dcss_crtc` may duplicate DRM core state if not kept consistently by the CRTC implementation.

## Test/Build Signals
Build validation is mostly compile-time: all C files using the header must agree on `struct dcss_plane`, `struct dcss_crtc`, and `struct dcss_kms_dev` layout. Runtime signals are indirect through successful DCSS KMS attach, plane creation with immutable zpos values 0-2, and CRTC initialization using this shared layout.
