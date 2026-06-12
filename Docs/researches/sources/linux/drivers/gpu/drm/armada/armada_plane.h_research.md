# Research: sources/linux/drivers/gpu/drm/armada/armada_plane.h

## Purpose
`armada_plane.h` defines the Armada-specific plane state extension and shared plane helper declarations used by primary and overlay planes.

## Important APIs/Data Structures
- `struct armada_plane_state` embeds `struct drm_plane_state` and caches hardware-ready source size, destination position/size, per-field addresses, pitches, and interlace state.
- Access macros such as `armada_src_hw()`, `armada_dst_yx()`, `armada_addr()`, and `armada_pitch()` hide the container conversion.
- Public helpers include plane calculation, atomic check, reset, duplicate/destroy state, cleanup, and primary-plane initialization.

## Control Flow
The header has no runtime control flow, but it defines the data passed from atomic check into atomic update.

## Dependencies
It relies on DRM plane state types and Armada C files to provide storage allocation and hardware programming.

## Integration Points
`armada_plane.c` owns the primary-plane implementation, while `armada_overlay.c` embeds this state inside `struct armada_overlay_state` to reuse geometry and address calculation.

## Risks
Cached fields must be recomputed on every relevant atomic state change. Bad interlace calculations would affect both primary and overlay programming because they share this state.

## Test/Build Signals
Build signals are successful Armada DRM compilation. Runtime coverage should include plane updates with panning, scaling, framebuffer changes, and interlaced modes.
