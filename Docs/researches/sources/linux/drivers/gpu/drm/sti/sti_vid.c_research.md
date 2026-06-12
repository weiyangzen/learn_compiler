# Research: sources/linux/drivers/gpu/drm/sti/sti_vid.c

## Purpose
`sti_vid.c` controls the VID compositor sub-block used with the HQVDP video plane. It masks/unmasks the video layer, programs output position/size, configures default picture controls, and selects BT.601 or BT.709 YCbCr-to-RGB conversion coefficients.

## Important APIs/Data Structures
Public functions are `vid_debugfs_init()`, `sti_vid_commit()`, `sti_vid_disable()`, and `sti_vid_create()`. Register constants cover control, alpha, viewport position/size, color key, matrix parameters, status, brightness/contrast, tint, and saturation.

## Control Flow
Creation allocates `struct sti_vid`, stores device/register/id, and initializes PSI enable, layer mask, opaque alpha, and default picture controls. `sti_vid_commit()` derives destination rectangle from the plane state and CRTC mode, aligns width/height to even values, clears the ignore bits, writes VTG-derived viewport start/end registers, and chooses BT.709 for source heights at least 720 or BT.601 otherwise. `sti_vid_disable()` sets the ignore mask bits.

## Dependencies
The file depends on DRM debugfs/file/print types, seq_file, local plane/VID/VTG helpers, and MMIO access.

## Integration Points
`sti_compositor.c` creates the VID block before planes/CRTCs. `sti_crtc_atomic_flush()` calls `sti_vid_commit()` when the HQVDP plane becomes updated and `sti_vid_disable()` when it is disabling. Debugfs is registered through compositor debugfs initialization.

## Risks
Colorimetry selection is based solely on source height, not explicit framebuffer or connector colorimetry metadata. Destination is clamped to CRTC bounds but source dimensions are trusted from plane state. VID is single-instance in the compositor data.

## Test/Build Signals
Runtime signals include VID debugfs register dumps, layer ignore bits clearing on HQVDP enable and setting on disable, correct viewport coordinates for scaled/cropped video, and no VID buffer-underflow status.
