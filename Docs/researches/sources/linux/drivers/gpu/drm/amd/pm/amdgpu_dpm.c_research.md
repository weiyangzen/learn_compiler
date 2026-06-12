# Research: sources/linux/drivers/gpu/drm/amd/pm/amdgpu_dpm.c

## Purpose

This file is the AMDGPU dynamic power-management facade. It exposes `amdgpu_dpm_*` helpers used by the rest of the driver and translates them into calls on `adev->powerplay.pp_funcs`, SW SMU helpers, or legacy DPM state updates. It centralizes PM locking, capability checks, and compatibility behavior across legacy PowerPlay, SW SMU, SR-IOV, display, reset, fan, overdrive, clock, power, sensor, and metrics paths.

## Important APIs/data structures

- `amdgpu_dpm_enable_bapm(adev, e)` wraps the `enable_bapm` powerplay callback.
- `amdgpu_dpm_is_legacy_dpm(adev)` detects the legacy case where `pp_handle` is the `amdgpu_device` itself.
- Clock and power helpers include `amdgpu_dpm_get_sclk`, `amdgpu_dpm_get_mclk`, `amdgpu_dpm_compute_clocks`, `amdgpu_dpm_get_dpm_freq_range`, `amdgpu_dpm_set_soft_freq_range`, `amdgpu_dpm_force_clock_level`, and display clock query/request helpers.
- Power-gating and media helpers include `amdgpu_dpm_set_powergating_by_smu`, `amdgpu_dpm_enable_uvd`, `amdgpu_dpm_enable_vcn`, `amdgpu_dpm_enable_vce`, `amdgpu_dpm_enable_jpeg`, and `amdgpu_dpm_enable_vpe`.
- Reset and low-power state helpers include BACO enter/exit/reset, mode1/mode2/link reset, MP1 state, SDMA/VCN reset, GFX IMU power-up, and GFX state change.
- User-facing PM control wrappers cover performance level, power state, PowerPlay table, overdrive, power profile mode, fan speed/control, power limits, feature masks, sensors, thermal/APU limits, GPU/PM/temp/XCP metrics, and debugfs.
- Key external data structures are `struct amdgpu_device`, `struct amd_pm_funcs`, `struct smu_context`, `struct pp_hwmgr`, PM state under `adev->pm`, `adev->powerplay.pp_handle`, and `adev->powerplay.pp_funcs`.

## Control flow

Most functions follow the same pattern: fetch `pp_funcs` or cast `pp_handle` to `struct smu_context`, reject unsupported configurations, lock `adev->pm.mutex`, call the backend function, unlock, and return the backend result or a conventional fallback such as `0`, `-EOPNOTSUPP`, `-ENOENT`, `-EINVAL`, or `false`.

`amdgpu_dpm_set_powergating_by_smu` adds state tracking. It maps `gate` to `POWER_STATE_OFF` or `POWER_STATE_ON`, skips redundant transitions through `adev->pm.pwr_state` except for multi-instance VCN, dispatches only supported IP block types, passes the VCN instance where needed, and updates the atomic power state on success.

Media enable functions are thin wrappers around power gating for modern chips. For SI-family UVD/VCE they instead mutate legacy `adev->pm.dpm` activity state and recompute clocks.

`amdgpu_dpm_compute_clocks` returns if DPM or the callback is unavailable, updates display bandwidth when CRTCs exist, waits for ready rings to drain fences, and then calls `pm_compute_clocks`.

`amdgpu_dpm_force_performance_level` is one of the more stateful paths. It rejects thermal-active changes, avoids no-op transitions, validates profile exit, toggles Raven GFXOFF around manual mode, enters or exits UMD state for profile modes by manipulating GFX clock/power gating, calls the backend, rolls back UMD state on failure, and updates `adev->pm.dpm.forced_level` on success.

Display-related helpers near the end are callback dispatchers for display configuration changes, clock tables, watermarks, display voltage requests, active display count, DCEF/FCLK hard minimums, memory-clock-switch policy, max sustainable clocks, UCLK states, and DPM clock tables.

## Dependencies

- Includes AMDGPU core, ATOM BIOS, I2C, DPM, display, PowerPlay HWMGR, SMU, PCIe, and Linux power supply headers.
- Depends on `adev->pm.mutex` being initialized and on `adev->powerplay.pp_funcs`/`pp_handle` being valid for the active PM backend.
- Uses SW SMU helper functions when `is_support_sw_smu(adev)` is true.
- Uses SR-IOV checks, APU flags, ASIC type, display state, ring/fence readiness, DRM logging, kernel mutexes, atomics, and power-supply AC/DC status.

## Integration points

- This file is the main integration layer between AMDGPU subsystems and backend PM implementations.
- Display integrates through bandwidth updates, display configuration callbacks, watermarks, active display count, memory clock switching, and clock/voltage requests.
- Reset integrates through BACO, mode1/mode2/link reset, MP1 state changes, and SDMA/VCN reset helpers.
- Media blocks integrate through UVD, VCN, VCE, JPEG, and VPE power gating.
- User interfaces such as sysfs/debugfs can route through the fan, power limit, overdrive, power profile, clock level, metrics, and sensor wrappers.
- RAS and reliability paths integrate through HBM bad page/channel reporting, RMA reason, ECC info, RAS SMU driver lookup, and thermal throttling counters.

## Risks

- Many wrappers assume `adev->powerplay.pp_funcs` is non-NULL before checking an individual callback; callers must ensure PM was initialized.
- Fallback return values are not uniform: unsupported paths may return `0`, `false`, `-EOPNOTSUPP`, `-ENOENT`, `-ENOSYS`, or `-EINVAL` depending on historical semantics.
- Locking is centralized on `adev->pm.mutex`; backend callbacks must avoid re-entering paths that would deadlock.
- Mixed legacy and SW SMU support makes `pp_handle` type-sensitive. `amdgpu_dpm_is_overdrive_supported` and `amdgpu_dpm_is_overdrive_enabled` explicitly avoid casting legacy handles to `struct pp_hwmgr`.
- Power-gating state caching can skip transitions, and VCN multi-instance handling is a special case.
- `amdgpu_dpm_force_performance_level` changes GFX gating outside the backend call and must roll back correctly on failures.
- SI-family UVD/VCE paths mutate legacy state and recompute clocks instead of using the SMU callback path.

## Test/build signals

- Build signals are successful compilation with prototypes and backend callback definitions from the PM headers included by the Makefile.
- Static warnings to watch are missing callback guards, bad `pp_handle` casts, and lock/unlock imbalance.
- Runtime smoke tests should exercise SW SMU and legacy PowerPlay devices, SR-IOV VF early-return paths, BACO/mode reset support checks, media block enable/disable, display reconfiguration, fan/power sysfs controls, overdrive paths, and metrics reads.
- Error-path tests should cover unsupported callbacks and verify the expected legacy return code for each public wrapper.
