# Research: sources/linux/drivers/gpu/drm/hyperv/hyperv_drm_modeset.c

## Purpose
- Implements the Hyper-V DRM KMS pipeline: connector, CRTC, primary plane, encoder, mode validation, dirty updates, and panic scanout support.
- Copies shmem framebuffer contents into the synthetic VRAM aperture and notifies the host of display/dirty changes.

## Important APIs/Data Structures
- `hyperv_blit_to_vram_rect()` copies framebuffer rectangles into mapped VRAM.
- Connector helpers expose preferred and maximum modes derived from host protocol data.
- Plane callbacks validate size/format, update the host situation, copy framebuffer damage, send dirty rectangles when needed, and expose panic scanout operations.
- `hyperv_mode_config_init()` configures mode limits, preferred depth, shadow preference, mode-config callbacks, and initializes the simple pipe objects.
- Supported formats are `DRM_FORMAT_XRGB8888` and `DRM_FORMAT_ARGB8888` with linear modifiers.

## Control Flow
- Connector mode enumeration adds the preferred host mode.
- CRTC atomic enable announces the active screen parameters to the VSP.
- Plane atomic check validates framebuffer dimensions and pitch against host maximums and local VRAM size.
- Plane atomic update computes damage, copies changed pixels into VRAM, and sends a dirty rectangle to the host if negotiated.
- Panic flush copies the current scanout buffer into VRAM and sends a full dirty update to make panic output visible.

## Dependencies
- Depends on DRM atomic helpers, format helpers, simple KMS object initialization, shmem framebuffer helpers, panic helpers, and Hyper-V protocol calls.
- Uses `struct hyperv_drm_device` for host mode limits and VRAM mapping state.

## Integration Points
- Called from VMBus probe after VRAM and VSP connection are initialized.
- Calls protocol functions `hyperv_update_situation()` and `hyperv_update_dirt()` to synchronize host state.
- Works with the driver-level shmem GEM setup from `hyperv_drm_drv.c`.

## Risks
- All scanout is CPU-copied from shmem to VRAM, so damage tracking and pitch calculations are performance- and correctness-critical.
- Mode/plane validation must keep dimensions within both negotiated maximums and mapped VRAM size.
- Dirty updates depend on protocol feature negotiation; if `dirt_needed` is wrong, host refresh can be missing or redundant.
- Panic flush runs in constrained context and must avoid assumptions that are valid only in normal atomic commits.

## Test/Build Signals
- Build verifies DRM helper callback signatures and panic-plane hooks.
- Runtime validation includes preferred mode creation, atomic modesets, damage-only updates, full-screen updates, suspend/resume redraw, and panic path smoke testing where possible.
