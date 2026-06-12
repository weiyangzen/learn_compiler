# Research: sources/linux/drivers/gpu/drm/mediatek/mtk_plane.h

## Purpose
Defines MediaTek-specific DRM plane state extensions and the plane initialization API.

## Important APIs/Data Structures
AFBC layout constants define data block size, header block size, and header alignment. `struct mtk_plane_pending_state` stores configuration flags, enable state, framebuffer and AFBC addresses, pitches, format/modifier, destination geometry, rotation, dirty markers, async markers, and color encoding. `struct mtk_plane_state` embeds DRM plane state plus pending state. `to_mtk_plane_state()` converts from base DRM state.

## Control Flow
No runtime flow exists in the header. It supplies the state shape updated by `mtk_plane.c` and later consumed by CRTC/display component code.

## Dependencies
Uses DRM CRTC types and Linux integer/DMA types. Callers need DRM plane state definitions before using the inline conversion helper.

## Integration Points
`mtk_plane_init()` is the public constructor for MediaTek planes. `mtk_ethdr_layer_config()` consumes `struct mtk_plane_state`, and CRTC code consumes pending dirty/config fields.

## Risks
Pending state is shared across atomic and async paths, so memory ordering and dirty flag interpretation matter. The structure mixes linear and AFBC fields, requiring callers to inspect `modifier` before using header address/pitch fields.

## Test/Build Signals
Build signal is successful inclusion by plane users and display components. Runtime signals are correct propagation of pending state from atomic plane updates into component register programming.
