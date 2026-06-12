# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_plane.h

## Purpose
`dpu_plane.h` declares the DPU plane interface and private plane state used by DRM atomic plane code.

## Important APIs/Data Structures
`struct dpu_plane_state` embeds `struct drm_plane_state` and adds arrays of `struct dpu_sw_pipe` and `struct dpu_sw_pipe_cfg`, assigned blend stage, QoS remap/pending flags, calculated bandwidth and clock, dirtyfb requirement, and framebuffer layout. `to_dpu_plane_state()` converts DRM plane state to DPU state. Public APIs cover plane flush, error state, fixed and virtual plane initialization, color fill, danger-signal control, and plane resource assignment.

## Control Flow
This header contains declarations only. Its state structure is populated during plane reset/duplicate, atomic check, resource assignment, and atomic update in `dpu_plane.c`.

## Dependencies
It includes DRM CRTC definitions, DPU KMS state, MDSS common types, and SSPP software pipe definitions.

## Integration Points
KMS calls `dpu_plane_init()` or `dpu_plane_init_virtual()` while creating DRM objects. CRTC/RM atomic paths call `dpu_assign_plane_resources()`. Flush and error helpers are used around commit and recovery paths.

## Risks
`PIPES_PER_PLANE` determines fixed array sizes; changes in multirect/stage policy must keep this state layout consistent. Callers must only inspect `pipe[]` entries that are assigned and have nonzero source rectangles.

## Test/Build Signals
Compile signals include successful use by KMS, CRTC, and plane implementation. Runtime signals include stable duplicated plane state, correct resource assignment data, and flush/update paths observing consistent pipe configuration.
