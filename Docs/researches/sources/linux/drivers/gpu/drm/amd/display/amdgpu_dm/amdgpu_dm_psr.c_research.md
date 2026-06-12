# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_psr.c

## Purpose
This file manages Panel Self Refresh support for AMD DM eDP links. It detects link capability, configures PSR or PSR-SU, enables static-screen entry behavior, disables PSR, and checks/waits for PSR state.

## Important APIs/Data Structures
Public APIs are `amdgpu_dm_set_psr_caps`, `amdgpu_dm_link_setup_psr`, `amdgpu_dm_psr_enable`, `amdgpu_dm_psr_disable`, `amdgpu_dm_psr_disable_all`, `amdgpu_dm_psr_is_active_allowed`, and `amdgpu_dm_psr_wait_disable`. It uses `dc_link`, `dc_stream_state`, `psr_config`, `psr_context`, `dc_static_screen_params`, and link `psr_settings`.

## Control Flow
Capability setup first rejects non-eDP, disconnected, or PSR-unsupported links. It chooses PSR-SU only if DMCUB, DCN version, panel type, ALPM, Y-coordinate, granularity, and debug mask checks pass; the current implementation then force-disables PSR-SU with a temporary return. Link setup computes power-module PSR config, applies Linux DM feature-mask fields, optionally sets PSR-SU DSC slice height, and calls `dc_link_setup_psr`. Enable computes refresh rate from timing, derives a static-frame delay of at least about 30 ms, programs static-screen triggers, applies PSR1 power optimizations, and allows PSR active through DC. Disable paths clear allow-active per stream or globally.

## Dependencies
The file depends on DC link APIs, DMUB service headers, AMD DM feature/debug masks, and power helper functions such as `mod_power_calc_psr_configs` and `mod_power_only_edp`.

## Integration Points
It is called from connector/link setup and atomic/display power flows that decide when eDP self-refresh may be active. It integrates with DC firmware through `dc_link_setup_psr`, `dc_link_set_psr_allow_active`, `dc_set_psr_allow_active`, and `dc_link_get_psr_state`.

## Risks
Incorrect timing-derived static-frame delay can affect PSR entry latency. The explicit PSR-SU disable means code paths may be compiled but not runtime-enabled. eDP panel instance 1 is forcibly disabled for PSR/replay policy. `amdgpu_dm_psr_wait_disable` busy-waits up to about 500 ms and requires a valid stream/link.

## Test/Build Signals
Runtime signals include DRM debug messages for enable/disable, link `psr_feature_enabled` state, PSR state reaching `PSR_STATE0` after disable, idle optimization toggling on IPS-capable DC, and suspend/resume or modeset sequences on eDP panels.
