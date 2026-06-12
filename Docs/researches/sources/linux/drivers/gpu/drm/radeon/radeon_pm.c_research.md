# Research: sources/linux/drivers/gpu/drm/radeon/radeon_pm.c

## Purpose

`radeon_pm.c` implements Radeon power management policy and device-facing controls for the DRM Radeon driver. It supports two broad paths: the older profile/dynamic PM mechanisms that directly select clock modes, and the newer DPM path that chooses BIOS-described power states and delegates ASIC-specific programming through `rdev->asic->dpm` callbacks. It also exposes sysfs, hwmon, debugfs, suspend/resume, ACPI power-source handling, UVD/VCE activity hooks, and display-change clock recomputation.

## Important APIs/Data Structures

- Public entry points in this file include `radeon_pm_init`, `radeon_pm_late_init`, `radeon_pm_fini`, `radeon_pm_suspend`, `radeon_pm_resume`, `radeon_pm_compute_clocks`, `radeon_pm_acpi_event_handler`, `radeon_dpm_enable_uvd`, `radeon_dpm_enable_vce`, and `radeon_pm_get_type_index`.
- The central state holder is `struct radeon_device`, especially `rdev->pm`, which tracks `pm_method`, legacy profile indices, current/requested clock modes, active CRTCs, delayed dynpm work, DPM user/internal states, requested/current power states, thermal state, media activity, forced performance level, and hwmon/debugfs/sysfs registration state.
- Legacy power management uses `struct radeon_power_state`, `struct radeon_pm_clock_info`, profile indexes such as `PM_PROFILE_HIGH_SH_IDX`, and state/action enums such as `DYNPM_STATE_ACTIVE` and `DYNPM_ACTION_UPCLOCK`.
- DPM uses `struct radeon_ps`, `enum radeon_pm_state_type`, ATOM PowerPlay classification bits, forced level values, and ASIC callback wrappers such as `radeon_dpm_init`, `radeon_dpm_enable`, `radeon_dpm_pre_set_power_state`, `radeon_dpm_set_power_state`, and `radeon_dpm_force_performance_level`.
- Userspace-facing attributes include `power_profile`, `power_method`, `power_dpm_state`, `power_dpm_force_performance_level`, plus hwmon attributes for temperature, fan PWM, SCLK, and VDDC.

## Control Flow

Initialization starts in `radeon_pm_init`, applies a small DPM quirk table, chooses `PM_METHOD_DPM` or legacy profile mode based on ASIC family, firmware availability, module policy, and quirks, then calls either `radeon_pm_init_dpm` or `radeon_pm_init_old`. The legacy path reads ATOM/COMBIOS power modes, initializes profiles, optional default clocks, hwmon, dynpm delayed work, and debugfs. The DPM path requires ATOM BIOS data, initializes hwmon and thermal work, sets boot/current DPM state, configures the ASIC, enables DPM, and records `dpm_enabled`.

Clock recomputation enters through `radeon_pm_compute_clocks`. The legacy branch counts enabled CRTCs, updates profile selections or dynpm states, and calls `radeon_pm_set_clocks`. That function drains rings under `ring_lock`, unmaps VRAM BO virtual mappings, obtains vblank references, invokes `radeon_set_power_state`, releases vblank references, and updates display bandwidth. `radeon_set_power_state` clamps requested SCLK/MCLK to defaults, synchronizes with vblank where possible, prepares PM programming, sequences voltage/PCIe/misc changes around clock changes, and commits current state indexes.

The DPM branch updates active CRTC masks/counts, high pixel-clock count, and AC power status, then calls `radeon_dpm_change_power_state_locked`. That routine reconciles user, thermal, and UVD state, picks a `struct radeon_ps` with `radeon_dpm_pick_power_state`, skips redundant programming when safe, otherwise locks memory-clock/ring state, performs pre-change hooks, updates display watermarks/configuration, drains rings, programs the new DPM power state, runs post-change hooks, updates current display state, and reapplies forced performance level.

Runtime stimuli feed back into the same recompute paths. ACPI power events update DPM AC state or legacy auto profile. Sysfs setters change profile/method/DPM state/forced level and recompute clocks when allowed. Thermal work may force an internal thermal state and low performance. UVD/VCE hooks mark media activity and recompute clocks or powergate UVD. Suspend/resume disables or re-enables DPM/dynpm and restores default clocks when needed.

## Dependencies

This file depends on Linux power, PCI, hwmon, power-supply, debugfs, workqueue, mutex/rwsem, sysfs, and DRM vblank/debugfs infrastructure. Radeon-internal dependencies include BIOS power table loaders, fence/ring APIs, TTM/GEM BO lists, display bandwidth management, CRTC scanout position, clock/voltage setters, ASIC-specific PM/DPM callbacks, and media block powergating callbacks. It includes `atom.h`, `avivod.h`, `r600_dpm.h`, `radeon.h`, and `radeon_pm.h`.

## Integration Points

- Driver lifecycle: `radeon_pm_init`, `radeon_pm_late_init`, suspend/resume, and fini are intended to be called from Radeon device initialization and teardown paths.
- Display integration: CRTC enablement, vblank availability, high pixel clocks, and display configuration changes directly influence selected clocks and DPM state.
- Memory/GPU scheduling: clock changes coordinate with fence-drained rings, VRAM BO unmapping, and the memory-clock lock to avoid changing clocks while GPU work or mappings are unsafe.
- Userspace integration: sysfs attributes under the device expose profile/method/DPM controls; hwmon exposes thermal/fan/clock/voltage readings; debugfs exposes `radeon_pm_info`.
- Platform integration: `power_supply_is_system_supplied()` and ACPI events affect AC/battery policy; PX switch-power state checks prevent PM operations while a switchable GPU is powered off.

## Risks

- Clock and voltage programming is hardware-sensitive; ordering mistakes around `radeon_pm_misc`, SCLK/MCLK changes, and vblank synchronization can cause hangs, display glitches, or instability.
- DPM state selection has many fallback paths and ASIC-family exceptions; changes can regress specific boards, especially those already represented by quirks.
- Concurrency is delicate: PM mutex, memory-clock rwsem, ring lock, delayed work cancellation, sysfs entry points, and suspend/resume paths must remain consistently ordered.
- Several callbacks are optional per ASIC. Code that assumes fan, voltage, SCLK, thermal, or DPM hooks exist can expose invalid sysfs/hwmon behavior or fail on older chips.
- PX/offline checks are repeated across readers and writers; missing one can touch powered-down hardware.

## Test/Build Signals

- Compile coverage should include `CONFIG_DRM_RADEON`, `CONFIG_HWMON`, `CONFIG_DEBUG_FS`, DPM-enabled ASICs, and legacy profile-only ASICs.
- Runtime signals include successful creation/removal of `power_profile`, `power_method`, `power_dpm_state`, `power_dpm_force_performance_level`, hwmon attributes, and `radeon_pm_info`.
- Useful functional checks are mode changes with one and multiple CRTCs, AC/battery transitions, suspend/resume, UVD/VCE playback start/stop, thermal threshold behavior, fan sysfs reads/writes where supported, and PX powered-off handling.
- Kernel logs should be watched for DPM init/resume failures, sysfs creation errors, "GUI not idle" messages, vblank warnings, and forced fallback to profile mode.
