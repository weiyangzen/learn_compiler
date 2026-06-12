# Research: sources/linux/drivers/gpu/drm/verisilicon/vs_primary_plane.c

## Purpose
Implements Verisilicon primary plane initialization and atomic plane programming for framebuffer address, stride, format, swizzle, size, position, blend, enable, and commit.

## Important APIs/Data Structures
`vs_primary_plane_init()` creates a DRM primary plane using chip-specific formats from `dc->identity.formats`. Atomic helper callbacks validate no-scaling plane state, enable/disable plane state, and update hardware registers.

## Control Flow
Atomic check gets the target CRTC state and calls `drm_atomic_helper_check_plane_state()` with no scaling. Update disables when invisible; otherwise it converts format, computes DMA address, writes framebuffer config/address/stride/position/size/blend registers, and sets the commit bit. Enable sets FB enable and display id before commit.

## Dependencies
Uses DRM atomic/plane/GEM helpers, regmap, `vs_crtc.h`, `vs_dc.h`, `vs_plane.h`, and `vs_primary_plane_regs.h`.

## Integration Points
Created by `vs_crtc_init()` and shares the CRTC output id for register selection. It relies on `vs_plane.c` helpers for format/address conversion.

## Risks
The disable path sets `VSDC_FB_CONFIG_EX_FB_EN` rather than clearing it, which is worth reviewing against hardware semantics. No scaling is allowed, and only single-plane DMA addresses are programmed.

## Test/Build Signals
Runtime signals include successful primary scanout, correct damage-independent atomic updates, format coverage, and no scaling acceptance. Build requires managed universal plane allocation helpers.
