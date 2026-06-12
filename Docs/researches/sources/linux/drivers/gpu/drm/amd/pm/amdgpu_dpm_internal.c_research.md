# Research: sources/linux/drivers/gpu/drm/amd/pm/amdgpu_dpm_internal.c

## Purpose

This file contains an internal DPM helper that derives display power-management configuration from the active DRM CRTC/connector state. It fills `adev->pm.pm_display_cfg` with active display count, vblank timing, refresh rate, first active CRTC information, pixel clocks, and default display clock.

## Important APIs/data structures

- `amdgpu_dpm_get_display_cfg(struct amdgpu_device *adev)` is the only function in the file.
- It writes `struct amd_pp_display_configuration *cfg = &adev->pm.pm_display_cfg`.
- It fills per-display `struct single_display_configuration` entries in `cfg->displays`.
- It reads DRM objects through `struct drm_device`, `struct drm_crtc`, `struct amdgpu_crtc`, and `struct amdgpu_connector`.
- Important output fields include `cfg->min_vblank_time`, `cfg->vrefresh`, `cfg->crtc_index`, `cfg->line_time_in_us`, `cfg->display_clk`, `cfg->num_display`, plus each display's `controller_id` and `pixel_clock`.

## Control flow

The function starts by setting `cfg->min_vblank_time` to `0xffffffff`, treating no active displays as maximum vblank time. If CRTCs exist and mode configuration is initialized, it walks `ddev->mode_config.crtc_list`. Disabled CRTCs are skipped.

For each active CRTC, it converts to AMDGPU CRTC/connector types, selects the next display slot, and, if the hardware mode has a pixel clock, computes refresh rate with `drm_mode_vrefresh`. It calculates vblank pixels from horizontal total and the vertical blanking span plus border, then converts that to microseconds using the mode clock. For refresh rates above 120 Hz it forces vblank time to zero because the legacy non-DC code has memory-clock switching issues at high refresh rates. It tracks the minimum vblank time and records the first active display's refresh rate.

It then finds the lowest active CRTC ID and stores that CRTC's line time. For every active display it records controller ID and connector pixel clock. Finally, it copies `adev->clock.default_dispclk` to `cfg->display_clk` and stores the active display count.

## Dependencies

- Includes AMDGPU core, display, HWMGR, SMU, and the internal DPM header.
- Depends on DRM mode configuration lists being initialized when `adev->mode_info.mode_config_initialized` is true.
- Uses `adev_to_drm`, `to_amdgpu_crtc`, `to_amdgpu_connector`, `list_for_each_entry`, and `drm_mode_vrefresh`.
- Depends on `adev->pm.pm_display_cfg` having enough `displays` entries for the number of active CRTCs.

## Integration points

- Feeds display timing information to DPM/PowerPlay/SMU display-configuration paths.
- Integrates active display scanout state with memory clock switching decisions through `min_vblank_time`.
- Integrates connector pixel clocks and default display clock with PM logic that may choose clock levels or watermarks.
- The high-refresh-rate guard is specifically an integration workaround for legacy non-DC memory-clock switching.

## Risks

- `cfg->vrefresh` and `cfg->crtc_index` are only conditionally updated here; callers must ensure the configuration structure is initialized appropriately before reuse.
- The function increments `num_crtcs` for each active CRTC without an explicit bounds check against the `displays` array in this file.
- Integer arithmetic can lose precision in `vblank_time_us = vblank_in_pixels * 1000 / clock`, and a zero mode clock skips timing updates entirely.
- The connector is taken from `amdgpu_crtc->connector`; malformed or transitional display state could make that pointer invalid if callers do not serialize correctly.

## Test/build signals

- Build signal is successful compilation against DRM and AMDGPU display type definitions.
- Runtime display tests should cover no active displays, one active display, multiple active displays, high-refresh modes above 120 Hz, zero-clock modes, and lowest-CRTC selection.
- PM validation should verify that downstream display configuration changes receive the expected `num_display`, `min_vblank_time`, `vrefresh`, pixel clocks, and default display clock.
