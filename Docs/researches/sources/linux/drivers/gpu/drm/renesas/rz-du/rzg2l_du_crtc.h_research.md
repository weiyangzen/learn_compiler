# Research: sources/linux/drivers/gpu/drm/renesas/rz-du/rzg2l_du_crtc.h

## Purpose
This header defines the RZ/G2L DU CRTC private data and exported CRTC functions.

## Important APIs and Data Structures
`struct rzg2l_du_crtc` embeds `struct drm_crtc` and tracks the owning device, initialization state, vblank enable flag, pending page-flip event, wait queue, VSP pointer and pipe, optional source names, reset, and three clocks. `struct rzg2l_du_crtc_state` embeds `drm_crtc_state` and stores an output bitmask. Inline converters expose CRTC state containers.

## Control Flow
The header contains inline container conversions and declarations for creation and page-flip completion. Runtime CRTC behavior lives in the C implementation.

## Dependencies
It depends on DRM CRTC/writeback declarations, Linux wait queues/spinlocks, and VSP1 headers. It forward-declares clock, reset, VSP, and format structures.

## Integration Points
The driver device embeds an array of these CRTCs. VSP, KMS, and encoder code access the CRTC's VSP pipe, output state, and pending event state through this shared definition.

## Risks
`RZG2L_DU_MAX_CRTCS` is one in the driver, and this struct reflects that simple topology. Future multi-CRTC support would need revisiting event, VSP, and routing assumptions.

## Test and Build Signals
Compile coverage is supplied by CRTC, VSP, KMS, and driver files. Runtime validation is page-flip event handling and correct association of CRTC to VSP pipe.
