# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crtc.c

## Purpose

`amdgpu_dm_crtc.c` implements AMDGPU DM CRTC object creation, state lifetime, vblank/vupdate interrupt control, panel self-refresh coordination, idle optimization work, CRTC atomic validation, and CRTC function/helper registration.

It bridges DRM CRTC callbacks to AMD DC, AMDGPU IRQ management, PSR/Replay policy, FreeSync/VRR state, and color/CRC hooks declared elsewhere.

## Important APIs and Data Structures

Public functions are `amdgpu_dm_crtc_handle_vblank`, `amdgpu_dm_crtc_modeset_required`, `amdgpu_dm_crtc_vrr_active_irq`, `amdgpu_dm_crtc_set_vupdate_irq`, `amdgpu_dm_crtc_vrr_active`, `amdgpu_dm_crtc_set_panel_sr_feature`, `amdgpu_dm_is_headless`, `idle_create_workqueue`, `amdgpu_dm_crtc_enable_vblank`, `amdgpu_dm_crtc_disable_vblank`, and `amdgpu_dm_crtc_init`.

Internal state helpers include `amdgpu_dm_crtc_destroy_state`, `amdgpu_dm_crtc_duplicate_state`, `amdgpu_dm_crtc_reset_state`, `amdgpu_dm_crtc_update_crtc_active_planes`, and `amdgpu_dm_crtc_count_crtc_active_planes`.

`amdgpu_dm_crtc_funcs` installs DRM CRTC callbacks for reset, destroy, atomic state duplication/destruction, CRC source handling, vblank enable/disable, vblank timestamp/counter, debugfs late registration, and private color properties when enabled.

`amdgpu_dm_crtc_helper_funcs` installs atomic check, mode fixup, disable, and scanout-position callbacks.

Important data structures are `struct amdgpu_crtc`, `struct dm_crtc_state`, `struct vblank_control_work`, `struct idle_workqueue`, `struct amdgpu_dm_ism_config`, and DC stream/link PSR/Replay settings.

## Control Flow

`amdgpu_dm_crtc_handle_vblank` forwards the vblank event to DRM, then under `event_lock` sends pending cursor-only commit events when no pageflip is submitted and drops the vblank reference acquired for that event.

`amdgpu_dm_crtc_set_vblank` is the core vblank IRQ toggle. It rejects enable on an unconfigured CRTC, maps the CRTC index to an AMDGPU IRQ type, restores vblank counters when IPS/self-refresh may have reset them, toggles vupdate IRQs for VRR, gets or puts CRTC and pageflip IRQs, optionally toggles secure-display vline0 IRQs, and queues `vblank_control_work` to update active vblank count and idle-state-machine events.

`amdgpu_dm_crtc_set_panel_sr_feature` decides when Replay or PSR may be enabled or disabled based on VRR state, vblank counter state, whether entry is allowed, whether self-refresh is already active, and whether secure-display CRC windows are active. PSR1 is disabled when vblank is enabled; Replay and newer PSR behavior is less aggressively disabled.

`amdgpu_dm_idle_worker` periodically disables and re-enables DC idle optimizations while checking headless state and PSR active allowance. `idle_create_workqueue` allocates and initializes the work item state.

CRTC state duplication retains the DC stream and copies DM-specific fields such as active planes, FreeSync state, color-management flags, CRC skip count, MPO request, ABM level, and cursor mode. State destruction releases the retained stream and frees the state.

Atomic check updates active-plane count, rejects enabled CRTCs without the primary plane, rejects async flips that are not fast updates, pulls in the primary plane for VRR handling when needed, and validates the DC stream with `dc_validate_stream`.

`amdgpu_dm_crtc_init` allocates a cursor plane and CRTC, initializes the DRM CRTC with primary/cursor planes and DM callbacks, initializes ISM, resets state, stores cursor limits and IDs, advertises color-management LUT sizes, sets legacy gamma size, and optionally attaches AMD private CRTC color properties.

## Dependencies

The file includes DRM vblank and atomic helper headers, DC, AMDGPU core headers, PSR/Replay helpers, CRTC and plane DM headers, trace support, and debugfs support.

It depends on AMDGPU IRQ APIs (`amdgpu_irq_get`, `amdgpu_irq_put`, CRTC/pageflip/vline0 IRQ objects), DC interrupt APIs (`dc_interrupt_set`), DC validation, PSR/Replay helpers, DRM atomic helper functions, and ISM helpers.

CRC integration depends on declarations from `amdgpu_dm_crc.h` included indirectly through `amdgpu_dm.h`; secure-display-specific checks are guarded by `CONFIG_DRM_AMD_SECURE_DISPLAY`.

Private CRTC color-property callbacks are compiled only with `AMD_PRIVATE_COLOR`; debugfs CRTC registration is compiled only with `CONFIG_DEBUG_FS`.

## Integration Points

The CRTC function table wires `amdgpu_dm_crc.c` into DRM debugfs CRC operations. Vblank handling is the path that enables CRC sampling and cursor-only event completion.

The color-management properties advertised here are consumed by `amdgpu_dm_color.c`, especially the degamma/gamma LUT sizes and optional private regamma transfer-function property.

Panel self-refresh policy integrates with `amdgpu_dm_psr`, `amdgpu_dm_replay`, secure-display CRC windows, and the idle workqueue stored in `amdgpu_display_manager`.

Atomic check relies on update types and stream state prepared by broader atomic code outside this subset, while DC stream validation is the final hardware-facing check in this file.

## Risks

Vblank enable/disable has multiple side effects: IRQ references, vupdate IRQ state, pageflip IRQ state, vline0 IRQ state, DRM vblank restore, ISM events, and active-vblank counts. Partial failure after some IRQ operations can leave reference balance tricky if callers do not unwind at a higher level.

The pageflip interrupt selection has a TODO noting no guarantee that frontend index maps to backend index. That can affect correctness on hardware with nontrivial frontend/backend mappings.

`vblank_control_work` allocation uses `GFP_ATOMIC`; allocation failure returns `-ENOMEM` after IRQ references may already have been acquired or released.

State duplication and destruction retain/release `dc_stream_state` but include TODOs about stream object flattening. Lifetime changes to DC streams require careful updates here.

Atomic check rejects CRTC enable without the primary plane to protect hardware and legacy cursor behavior. Userspace that expects cursor-only enable will receive `-EINVAL`.

Idle optimization work loops while enabled and sleeps between HPD detection windows. Incorrect enable/running state updates could affect IPS residency or display wake behavior.

## Test and Build Signals

Build coverage should include `CONFIG_DEBUG_FS`, `CONFIG_DRM_AMD_SECURE_DISPLAY`, and `AMD_PRIVATE_COLOR` combinations because each changes installed CRTC callbacks.

Runtime tests should exercise vblank enable/disable reference balance, cursor-only commit event delivery, VRR active vupdate IRQ toggling, pageflip IRQ behavior, and vblank counter restoration with IPS/self-refresh.

Atomic tests should cover CRTC enable without primary plane, async flip with fast and non-fast updates, VRR commits pulling primary plane state, streamless reset paths, and `dc_validate_stream` failure.

Panel tests should cover PSR1, PSR SU, Replay, VRR active state, secure-display CRC-window active state, and idle optimization scheduling.
