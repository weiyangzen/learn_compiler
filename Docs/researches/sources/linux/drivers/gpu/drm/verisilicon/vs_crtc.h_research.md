# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_crtc.h

## Purpose
Declares the Verisilicon CRTC wrapper type and CRTC construction API.

## Important APIs/Data Structures
`VSDC_DISP_TIMING_VALUE_MAX` defines the maximum timing field value used by mode validation. `struct vs_crtc` embeds `struct drm_crtc` and stores a backpointer to `struct vs_dc` plus an output id. `drm_crtc_to_vs_crtc()` performs container conversion.

## Control Flow
The header has no direct control flow. It provides declarations used by CRTC implementation, bridge output programming, DRM IRQ handling, and initialization code.

## Dependencies
Includes DRM CRTC and vblank headers, and forward-declares `struct vs_dc`.

## Integration Points
Used by `vs_crtc.c`, `vs_bridge.c`, `vs_drm.c`, and `vs_primary_plane.c` to share output identity and DC register access.

## Risks
The output id is used as a hardware register index, CRTC array index, pixel clock index, and vblank bit index. Any mismatch across users causes cross-output corruption.

## Test/Build Signals
Compile checks consumers against the shared wrapper type. Runtime signals are per-output CRTC creation and correct routing of display timing, bridge, and vblank operations.
