# Research: sources/linux/drivers/gpu/drm/sti/sti_plane.h

## Purpose
`sti_plane.h` defines the common STi plane abstraction used by GDP, HQVDP, cursor, mixer, CRTC, and debugfs code.

## Important APIs/Data Structures
The header defines descriptor encoding via `STI_PLANE_TYPE_SHIFT` and `STI_PLANE_TYPE_MASK`, plane types (`STI_GDP`, `STI_VDP`, `STI_CUR`, `STI_BCK`), IDs, full descriptors such as `STI_GDP_0` and `STI_HQVDP_0`, and lifecycle statuses from ready through disabled. `struct sti_fps_info` stores counters, timestamps, and display strings. `struct sti_plane` embeds `struct drm_plane` plus descriptor, status, and FPS state. `to_sti_plane()` performs container conversion.

## Control Flow
The header has no executable control flow. It defines the state machine shared across plane atomic helpers, CRTC flush, mixer programming, and VTG callbacks.

## Dependencies
It includes DRM atomic helper declarations for `struct drm_plane` and related state.

## Integration Points
Every STi plane implementation embeds `struct sti_plane`. `sti_crtc.c` switches on `status`; `sti_mixer.c` maps `desc` to layer masks and depth IDs; `sti_drv.c` reads `fps_info`; `sti_plane.c` initializes zpos properties.

## Risks
The descriptor encoding is used for type comparisons, including mask-based checks in CRTC disable flow. Adding new plane types requires updating string, mixer mask, depth, and status handling consistently.

## Test/Build Signals
Compile signals are successful container conversions across all plane users. Runtime validation is correct plane names, mixer mask mapping, zpos behavior, and status transitions through update/disable/flush.
