# Research: sources/linux/drivers/gpu/drm/sti/sti_vid.h

## Purpose
`sti_vid.h` declares the VID subdevice structure and control functions used by compositor, CRTC, and debugfs code.

## Important APIs/Data Structures
`struct sti_vid` stores device, register base, and ID. APIs are `sti_vid_commit()`, `sti_vid_disable()`, `sti_vid_create()`, and `vid_debugfs_init()`.

## Control Flow
The header has no executable flow. It defines the interface for creating a VID block, committing plane state to VID registers, disabling the VID layer, and registering debugfs dumps.

## Dependencies
It references DRM plane state and DRM minor types through declarations provided by includers.

## Integration Points
`sti_compositor.c` creates VID instances and initializes debugfs. `sti_crtc.c` calls commit/disable around HQVDP plane status changes.

## Risks
The interface does not carry explicit mode or colorimetry parameters beyond `drm_plane_state`; the implementation infers details from state and CRTC mode. Callers must ensure a valid VID instance exists for HQVDP.

## Test/Build Signals
Compile signals are clean linkage among compositor, CRTC, and VID implementation. Runtime signals are valid VID register programming when the HQVDP plane is active and debugfs presence for the VID block.
