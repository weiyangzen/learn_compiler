# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_hwmgr.h

## Purpose

`smu7_hwmgr.h` declares the SMU7 hardware-manager private data model used by `smu7_hwmgr.c` and related SMU7 PowerPlay modules. It defines SMU7 power-state layout, DPM tables, voltage/leakage tables, boot-state snapshots, display timing state, OverDriveNext state, profile-mode settings, memory-latency records, GPIO/I2C identifiers, and the public helper `smu7_get_sleep_divider_id_from_clock()`.

The header is not a standalone interface for general users. It is the internal contract between the SMU7 hardware manager implementation and neighboring AMDGPU PowerPlay modules that need to inspect or populate SMU7-specific backend state.

## Important APIs and Data Structures

The only function prototype declared here is:

- `uint8_t smu7_get_sleep_divider_id_from_clock(uint32_t clock, uint32_t clock_insr);`  
  This helper selects a deep-sleep divider ID for an engine clock while respecting the minimum stutter/self-refresh clock requirement.

Core constants include:

- `SMU7_MAX_HARDWARE_POWERLEVELS` set to 2, matching SMU7's two-level hardware power-state model.
- Voltage-control modes: `SMU7_VOLTAGE_CONTROL_NONE`, `SMU7_VOLTAGE_CONTROL_BY_GPIO`, `SMU7_VOLTAGE_CONTROL_BY_SVID2`, and `SMU7_VOLTAGE_CONTROL_MERGED`.
- `MAX_REGULAR_DPM_NUMBER` set to 8, the fixed maximum for regular DPM tables in this backend.
- `SMU7_MAX_DEEPSLEEP_DIVIDER_ID` and `SMU7_MINIMUM_ENGINE_CLOCK`, used for deep-sleep divider selection.
- I2C/DDC line and GPIO pin constants used by SMU7-related board-control paths.

Important structs:

- `struct gpu_pt_config_reg` describes a power-tune/config register patch: offset, mask, shift, value, and register-space type from `enum gpu_pt_config_reg_type`.
- `struct smu7_performance_level` stores one level's memory clock, engine clock, PCIe generation, and PCIe lane count.
- `struct smu7_power_state` is the SMU7-specific hardware power-state payload. It includes a `magic` value, UVD/VCE/SAM clocks, a display-compatibility flag, an SCLK threshold, a level count, and two `smu7_performance_level` entries.
- `struct smu7_dpm_level`, `struct smu7_single_dpm_table`, and `struct smu7_dpm_table` model enabled/value/parameter DPM levels for SCLK, MCLK, PCIe speed, VDDC, VDDCI, and MVDD.
- `struct smu7_clock_registers` captures clock and PLL register values that the implementation snapshots during ASIC setup.
- `struct smu7_leakage_voltage` maps up to eight AtomBIOS virtual leakage IDs to actual voltage values.
- `struct smu7_vbios_boot_state` stores boot-time voltage, SCLK, MCLK, PCIe generation, and PCIe lane data read from VBIOS/current hardware.
- `struct smu7_dpmlevel_enable_mask` stores the SMC enable masks for UVD, VCE, ACP, SAMU, SCLK, MCLK, and PCIe DPM levels.
- `struct smu7_odn_dpm_table` stores OverDriveNext editable core/memory DPM levels plus SCLK/MCLK voltage dependency tables and voltage limits.
- `struct profile_mode_setting` stores workload-profile hysteresis and activity target knobs for SCLK and MCLK.
- `struct smu7_mclk_latency_table` records memory-clock latency values used by display-aware MCLK-switching logic.
- `struct smu7_hwmgr` is the private backend state. It combines all tables, capabilities, feature flags, voltage-control state, cached register values, display timing, thermal settings, power-gating state, profile/OverDrive state, AVFS/CAC/power-containment settings, EDC leakage data, and assorted runtime flags.

## Control Flow

This header does not implement control flow, but its structures encode the state transitions used by the C implementation.

During backend initialization, `struct smu7_hwmgr` is allocated and attached to `pp_hwmgr::backend`. Fields such as voltage-control mode, DPM-disable keys, thermal thresholds, PCIe ranges, leakage tables, and feature flags are initialized from feature masks, platform capabilities, VBIOS data, and ASIC IDs.

During DPM setup, `smu7_dpm_table` is filled from VBIOS/PowerPlay dependency tables and copied into `golden_dpm_table`. The golden table becomes the baseline for OverDrive percentage reporting, ODN restore, and profile-mode calculations.

During power-state transitions, `smu7_power_state` instances represent requested/current hardware states, while `smu7_dpmlevel_enable_mask` carries the computed masks sent to SMC firmware. `need_update_smu7_dpm_table`, `mclk_ignore_signal`, and display timing fields decide whether tables must be reuploaded or whether the SMC should be told there is effectively no display for MCLK switching purposes.

During user controls, `smu7_odn_dpm_table` holds staged OverDriveNext edits until commit, and `profile_mode_setting` holds the active SCLK/MCLK DPM hysteresis/activity policy.

## Dependencies

The header includes `hwmgr.h` and `ppatomctrl.h`, so it depends on PowerPlay manager types, AtomBIOS voltage table types, and related dependency-table declarations.

Several fields use types declared outside this file:

- `pp_atomctrl_voltage_table`, `AtomCtrl_HiLoLeakageOffsetTable`, and `AtomCtrl_EDCLeakgeTable` from AtomBIOS control layers.
- `phm_ppt_v1_clock_voltage_dependency_record`, `phm_odn_clock_levels`, and related PHM/PPT structs from PowerPlay table processing headers included indirectly or by users of this header.
- Platform capability, feature-mask, and dynamic-state contracts from `hwmgr.h`.

The data layout also implicitly depends on SMC firmware capacity constants such as the maximum number of DPM levels and voltage levels returned by SMU manager helpers in the implementation.

## Integration Points

`struct smu7_hwmgr` is the main integration point. It is stored behind the generic `pp_hwmgr` backend pointer and then shared across SMU7 hardware-manager, SMU manager, thermal, power-tune, clock-gating, and BACO code.

`struct smu7_power_state` integrates SMU7 with the generic `pp_power_state` model. The C implementation casts the generic hardware state to this type after checking the magic value.

Voltage tables and leakage tables integrate AtomBIOS data with SMC programming. The backend stores both raw control mode selection and patched voltage tables so that later initialization and transition code can construct SMC voltage state.

The OverDriveNext and profile structs integrate sysfs/user-level performance controls with the same DPM table and SMC upload mechanisms used by normal power-policy transitions.

Display timing and MCLK latency structures connect the display manager's requirements to SMU7 clock switching. They allow state adjustment code to avoid display glitches by disabling or constraining memory-clock switching.

## Risks

Several arrays have fixed sizes (`MAX_REGULAR_DPM_NUMBER`, `SMU7_MAX_LEAKAGE_COUNT`, two hardware power levels). Callers must ensure VBIOS, firmware, and user-provided table counts are trimmed before indexing or copying into these arrays.

The header collects many unrelated runtime flags in one large backend struct. This makes ordering important: fields such as `soft_regs_start`, `need_update_smu7_dpm_table`, `last_mclk_dpm_enable_mask`, `mclk_ignore_signal`, voltage-control mode, and leakage tables must be initialized before the implementation paths that consume them.

Some fields encode chip-specific policy rather than pure state, for example `disable_edc_leakage_controller`, `vddc_phase_shed_control`, `ulv_supported`, and PCIe performance ranges. Reusing the struct for new ASIC variants without auditing these assumptions can enable invalid paths.

The `smu7_power_state` layout assumes at most two hardware performance levels. Any change to the generic PowerPlay state model or SMU firmware expectations would require coordinated changes in both this header and the C implementation.

The public helper declaration has no context parameter, so `smu7_get_sleep_divider_id_from_clock()` relies entirely on its clock arguments and constants. Callers must pass clocks in the expected unit and already enforce chip/display constraints.

## Test and Build Signals

Build-time validation should catch missing type declarations, callback signature drift, and structure field name mismatches in users of this header. Because the header depends on PowerPlay and AtomBIOS types, it should be built with AMDGPU PowerPlay and SMU7-relevant configurations enabled.

Runtime signals come from the implementation that consumes these structures: successful backend init/fini, successful DPM table setup, correct sysfs clock and OverDrive output, stable display-aware MCLK switching, valid thermal/fan reporting, and successful SMC DPM enable/disable.

Focused validation should include PP table versions V0 and V1, OverDrive enabled/disabled, feature masks that disable SCLK/MCLK/PCIe DPM individually, EVV and non-EVV voltage patching, display/no-display transitions, and chips with fewer than the maximum DPM levels.
