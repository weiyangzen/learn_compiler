# Research: sources/linux/drivers/gpu/drm/amd/pm/inc/amdgpu_dpm.h

## Purpose

`amdgpu_dpm.h` is the public AMDGPU dynamic power management contract used by PM sysfs, display, reset, media, RAS, and device lifecycle code. It defines the common data carried in `adev->pm`, legacy DPM power-state descriptions, thermal/fan tables, SMU I2C state, and the broad set of `amdgpu_dpm_*` entry points that hide ASIC-specific PowerPlay or SMU implementations.

## Important APIs And Data Structures

The header defines power and platform enums such as `enum gfx_change_state`, `enum amdgpu_int_thermal_type`, `enum amdgpu_runpm_mode`, and `enum ip_power_state`. `BACO_SUPPORT` and `MACO_SUPPORT` mark runtime power-management capabilities, while `SMU_DEBUG_*`, `MAX_SMU_I2C_BUSES`, and `OD_OPS_SUPPORT_*` describe SMU debug and overdrive support bits.

Legacy power-state data starts with `struct amdgpu_ps`, which records VBIOS flags, UVD/VCE clocks, VCE activity, and ASIC-private state. `struct amdgpu_dpm_dynamic_state` groups voltage/frequency dependency tables, valid SCLK/MCLK arrays, AC/DC clock-voltage limits, leakage and phase-shedding tables, and optional PPM/CAC TDP tables.

Thermal and fan state is represented by `struct amdgpu_dpm_thermal` and `struct amdgpu_dpm_fan`. Thermal state stores thresholds for edge, hotspot, memory, and SW CTF handling plus an IRQ source and work item. Fan state stores temperature/PWM curve points, delays, default sensitivity, and firmware fan-control state.

`struct amdgpu_dpm` is the per-device DPM runtime model. It tracks available power states, current/requested/boot/media states, VCE levels, user and last PM states, platform caps, timing parameters, dynamic-state tables, fan state, TDP and leakage controls, special active flags, thermal state, and current forced level.

`struct amdgpu_pm` is the top-level PM field embedded in `struct amdgpu_device`. It holds current/default clocks, I2C and hwmon state, DPM enable/sysfs flags, the `struct amdgpu_dpm` instance, firmware metadata, PCIe masks, display configuration, SMU private-buffer information, PowerPlay feature mask, SMU I2C adapters, PM attribute lists, per-IP power state atomics, SMU debug mask, forced-state state, stable-pstate context lock, config-table settings, runtime-PM mode, and overdrive kobject state.

The function declarations cover sensor reads, APU thermal limits, power/clock gating, clock queries, XGMI pstate, power profiles, BACO/mode/link reset, MP1 state, DF C-state, fan boost, media-engine power, SMU firmware loading, passthrough SBR, RAS data transfer, frequency ranges, watermarks, GFXOFF residency, thermal throttling, ECC info, legacy power states, performance levels, PowerPlay tables, overdrive edits, DPM clock levels, feature masks, metrics, fan control, power limits, debugfs printing, display PM services, PM policies, SDMA/VCN reset support, temperature-metric support, and RAS-SMU driver lookup.

## Control Flow

This header does not contain executable control flow. Its control-flow role is contractual: callers obtain PM state through `struct amdgpu_pm` and call `amdgpu_dpm_*` helpers; the selected implementation underneath handles the actual SMU or legacy DPM work.

The declared API groups imply common flows. Sysfs and hwmon code read sensors, metrics, limits, fan data, and clock levels, or write performance levels, DPM masks, power profiles, overdrive tables, fan targets, and power caps. Device lifecycle and reset code call BACO/mode/link reset helpers, MP1 state changes, firmware loading, power-gating/clock-gating functions, and media-engine enablement. Display code calls display configuration, watermark, clock validation, and minimum clock helpers. RAS code calls ECC, bad-page, bad-channel, RMA, and RAS-SMU lookup helpers.

## Dependencies

The declarations assume AMDGPU core types such as `struct amdgpu_device`, `struct amdgpu_bo`, `struct amdgpu_ctx`, `struct amdgpu_irq_src`, and `struct amdgpu_i2c_chan`. They also depend on PowerPlay/SMU enums and structs including `enum amd_pp_sensors`, `enum pp_clock_type`, `enum amd_pm_state_type`, `enum amd_dpm_forced_level`, `enum amd_pp_task`, `enum PP_SMC_POWER_PROFILE`, `enum pp_power_limit_level`, `enum pp_power_type`, `enum smu_event_type`, `enum smu_temp_metric_type`, `enum pp_pm_policy`, and display clock/watermark structures.

Linux dependencies visible in the structures include workqueues, I2C adapters, mutexes, atomics, firmware handles, and list heads. Because this is a shared header, include ordering elsewhere must provide those type definitions or forward declarations.

## Integration Points

`amdgpu_pm.c` is a primary consumer for sysfs, hwmon, overdrive, PM policy, metrics, and debugfs operations. Display code integrates through display configuration, validation clocks, watermarks, memory-clock switching, and hard-min clock controls. Device initialization and recovery integrate through SMU firmware loading, BACO/mode/link resets, MP1 state, GFX feature enabling, power-gating, clock-gating, and media-engine power controls.

Legacy DPM and modern SMU implementations both satisfy this header. The common declarations let callers avoid directly depending on ASIC-specific files while still accessing GPU power state, thermal, fan, and metrics behavior.

## Risks

This header is a high-fanout ABI inside the driver. Changing `struct amdgpu_pm` or `struct amdgpu_dpm` can affect many source files through `adev->pm` field offsets and initialization assumptions. Changing function signatures requires synchronized updates across legacy DPM, PowerPlay, SMU, display, PM sysfs, reset, and RAS code.

Several structures contain raw pointers to dynamically allocated tables or firmware/BO resources. Lifetime is not expressed in this header, so users must rely on implementation ordering. Misusing these fields before DPM init or after teardown can lead to null dereferences, stale pointers, or hardware access while suspended.

Many functions return `-EOPNOTSUPP` to drive sysfs visibility. Implementations must preserve that convention; returning a generic failure can expose unsupported nodes or hide supported ones incorrectly.

## Test And Build Signals

Build coverage should include legacy SI/CIK DPM, modern SMU paths, display-enabled builds, RAS-enabled paths, debugfs, and runtime-PM configurations. Good compile signals are missing prototypes, incompatible pointer types, incomplete enum declarations, and structure-field drift in code that embeds or reads `adev->pm`.

Runtime signals include successful PM sysfs creation, hwmon registration, display clock validation, suspend/resume, BACO or other reset paths, media-engine power toggles, fan and power-limit operations, metrics reads, and RAS data exchange on hardware that supports those features.
