# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu8_hwmgr.c

## Purpose

This file is the SMU8 hardware-manager backend, used for Carrizo/Stoney-style integrated GPUs. It initializes backend state, reads AtomBIOS integrated-system information, patches and uploads SMU clock tables, manages SCLK/UVD/VCE/ACP DPM limits, handles power gating, exposes clock and sensor queries, and installs the `pp_hwmgr_func` callback table.

## Important APIs/Data Structures

- The backend state is `struct smu8_hwmgr`, stored in `hwmgr->backend`.
- Power states are represented by `struct smu8_power_state`; `smu8_magic` and cast helpers validate that generic `pp_hw_power_state` storage is really SMU8-specific.
- Dependency tables from `hwmgr->dyn_state` drive clock levels: SCLK VDDC/VDDGFX, UVD, VCE, ACP, and display/DAL power-level tables.
- SMC-facing routines use messages such as `PPSMC_MSG_EnableAllSmuFeatures`, `PPSMC_MSG_DisableAllSmuFeatures`, `PPSMC_MSG_SetSclkSoftMin`, `PPSMC_MSG_SetSclkSoftMax`, `PPSMC_MSG_SetUvdHardMin`, `PPSMC_MSG_SetEclkHardMin`, and power-gating messages for UVD/VCE/ACP.
- The exported initializer `smu8_init_function_pointers` assigns `hwmgr->hwmgr_func = &smu8_hwmgr_funcs` and `hwmgr->pptable_func = &pptable_funcs`.

## Control Flow

- Backend initialization allocates `struct smu8_hwmgr`, initializes default policy/capability flags, reads `ATOM_INTEGRATED_SYSTEM_INFO_V1_9`, copies boot clocks, NB p-state clocks, display clocks, voltage indices, HTC limits, and UMA channel count, then constructs boot state.
- ASIC setup uploads the PowerPlay table to SMU when required, patches the SMU8 fusion clock table with dependency-table frequencies, voltages, and DFS dividers, then initializes SCLK, UVD, VCE, and ACP DPM min/max limits and initial power-gate state.
- Dynamic state management enable programs voting clients, enables SCLK DPM, applies bootup SCLK soft min/max, resets ACP boot level, and records UMD p-state clocks.
- Power-state changes update SCLK limits from display constraints, stable-pstate policy, deep-sleep thresholds, watermark frequency, NB DPM enablement, and low-memory p-state selection.
- Forced DPM levels send SCLK soft min/max requests to select highest, lowest, or automatic bounds.
- UVD and VCE power-gating paths coordinate AMDGPU IP power/clock gating with SMU power on/off messages and DPM feature enablement. UVD also toggles low-memory p-state for 4K Stoney decode.
- Sensor reads dispatch by sensor id, returning SCLK, VDDNB, VDDGFX, UVD/VCE clocks, GPU load, UVD/VCE power state, or temperature.

## Dependencies

- Includes span AtomBIOS/PPT parsing (`atom-types.h`, `atombios.h`, `processpptables.h`), SMU8 register definitions (`smu/smu_8_0_d.h`, `smu/smu_8_0_sh_mask.h`, `smu8_fusion.h`), PowerPlay core (`hwmgr.h`, `hardwaremanager.h`, `power_state.h`, `pp_thermal.h`), and SMU message definitions (`cz_ppsmc.h`, `smumgr.h`).
- It calls `smu_atom_get_data_table`, `smum_download_powerplay_table`, `smum_upload_powerplay_table`, and SMC message helpers.
- Clock divider programming depends on `atomctrl_get_engine_pll_dividers_kong`.
- Power gating integrates with `amdgpu_device_ip_set_powergating_state` and `amdgpu_device_ip_set_clockgating_state`.

## Integration Points

- `smu8_hwmgr_funcs` is the central integration surface for PowerPlay core. It supplies backend init/fini, ASIC setup, DPM enable/disable, power-state set, clock queries, sensor reads, UVD/VCE/ACP power gating, CAC buffer notification, and thermal range reporting.
- The PowerPlay table callback path uses `pp_tables_get_num_of_entries` and `pp_tables_get_entry` to populate SMU8 power states.
- Display configuration fields such as `min_core_set_clock`, `min_core_set_clock_in_sr`, `min_mem_set_clock`, and display count directly affect SCLK and NB p-state decisions.
- AtomBIOS integrated-system data is mandatory for boot clocks, NB p-state clocks, HTC limits, and display clock limits.

## Risks

- `smu8_upload_pptable_to_smu` assumes dependency-table counts are within `SMU8_MAX_HARDWARE_POWERLEVELS`; exceeding this returns failure before upload.
- Backend init leaks `hwmgr->backend` if initialization fails after allocation because the failure path returns without freeing the partially allocated backend.
- Several SMC sends ignore return values in lower-risk setters. Firmware failures can leave local `smu8_hwmgr` state different from actual hardware state.
- The sensor path checks index ranges against `SMU8_MAX_HARDWARE_POWERLEVELS`, but not always against the specific dependency-table count. Bad current-profile indices can still risk invalid table access if firmware reports inconsistent values below the max.
- Power-gating order matters: changing AMDGPU IP gating before or after SMC power messages can affect resume, clock gating, and media block availability.
- Integrated-system-info revision is fixed at content revision 9. Unsupported revisions fail backend initialization.

## Test/Build Signals

- Build signal: this file must resolve SMU8 fusion table layouts, CZ SMC message ids, AtomBIOS integrated-system structures, and the full `pp_hwmgr_func` callback shape.
- Initialization signal: `smu8_hwmgr_backend_init` should return zero only when default policy setup, integrated-system-info parsing, and boot-state construction succeed.
- ASIC setup signal: `smu8_setup_asic_task` should successfully upload the patched clock table and initialize all DPM limits.
- Runtime signal: sysfs clock-level emission should show SCLK/MCLK levels with the current level marked, sensor reads should return four-byte values, and UVD/VCE power sensors should reflect power-gated state.
- Power-gating signal: media playback and encode paths should trigger UVD/VCE ungate, DPM update, and later gate without SMC errors.
