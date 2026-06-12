# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crtc.h

## Purpose

`amdgpu_dm_crtc.h` declares the AMDGPU DM CRTC helper API implemented by `amdgpu_dm_crtc.c`. It exposes CRTC initialization, vblank/vupdate control, VRR state queries, panel self-refresh coordination, and modeset-required checks to the rest of the display manager.

## Important APIs and Data Structures

The header declares `amdgpu_dm_crtc_set_panel_sr_feature`, which coordinates PSR/Replay entry and exit around vblank state, VRR state, and secure-display CRC-window activity.

It declares vblank and interrupt helpers: `amdgpu_dm_crtc_handle_vblank`, `amdgpu_dm_crtc_set_vupdate_irq`, `amdgpu_dm_crtc_enable_vblank`, and `amdgpu_dm_crtc_disable_vblank`.

It declares state-query helpers `amdgpu_dm_crtc_vrr_active_irq`, `amdgpu_dm_crtc_vrr_active`, and `amdgpu_dm_crtc_modeset_required`.

It declares `amdgpu_dm_crtc_init`, which creates and registers a DRM CRTC with primary and cursor planes for a given link/CRTC index.

The header introduces no structures of its own. It references `struct amdgpu_display_manager`, `struct amdgpu_crtc`, `struct dc_stream_state`, `struct drm_crtc_state`, `struct drm_crtc`, `struct dm_crtc_state`, and `struct drm_plane`.

## Control Flow

This header has no runtime control flow. Its declarations describe the control points used by atomic, IRQ, and initialization code.

The expected flow is that display setup calls `amdgpu_dm_crtc_init`, DRM vblank callbacks call the vblank enable/disable helpers, IRQ handlers call `amdgpu_dm_crtc_handle_vblank`, and panel self-refresh policy calls `amdgpu_dm_crtc_set_panel_sr_feature` when vblank state or commit behavior changes.

## Dependencies

The header assumes the relevant DRM, AMDGPU, DM, and DC types are declared before use. It is intended for inclusion from display-manager source files that already have the surrounding type context.

Implementation dependencies live in `amdgpu_dm_crtc.c`, including DRM atomic/vblank helpers, AMDGPU IRQ APIs, DC interrupt APIs, PSR/Replay helpers, and debugfs/color optional code.

## Integration Points

`amdgpu_dm_crtc.c` implements every declaration in this header. Other DM files use these helpers to create CRTCs, control vblank IRQs, query VRR state, and handle panel self-refresh behavior.

`amdgpu_dm.h` declares related shared structures such as `struct vblank_control_work`, `struct idle_workqueue`, and `struct dm_crtc_state`, which are consumed by the CRTC implementation.

CRC and color integration are not declared directly here, but CRTC initialization and vblank handling connect to `amdgpu_dm_crc.c` and `amdgpu_dm_color.c` through the implementation file.

## Risks

Because this header uses forward-declared types without including all definitions, new users must include it in a context where DRM/DC/DM types are already known.

The API separates IRQ-context VRR state (`amdgpu_dm_crtc_vrr_active_irq`) from atomic-state VRR state (`amdgpu_dm_crtc_vrr_active`). Callers must choose the helper matching their locking and state context.

Vblank enable/disable helpers have hardware side effects and can fail on enable. Callers should preserve DRM vblank reference expectations and handle error returns.

## Test and Build Signals

Compilation verifies that declarations match the implementation and that call sites have appropriate type visibility.

Runtime signals are indirect: successful CRTC registration, working vblank callbacks, correct vupdate IRQ behavior in VRR, and panel self-refresh decisions that match the implementation contract.
