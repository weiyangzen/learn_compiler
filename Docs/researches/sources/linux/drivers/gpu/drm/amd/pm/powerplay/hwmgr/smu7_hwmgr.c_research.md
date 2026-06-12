# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/smu7_hwmgr.c

## Purpose

`smu7_hwmgr.c` is the SMU7/VI-family AMDGPU PowerPlay hardware-manager implementation. It supplies the `pp_hwmgr_func` callback table for SMU7 ASICs and owns the practical policy-to-firmware path for dynamic power management: backend allocation, VBIOS/PowerPlay table interpretation, voltage/leakage patching, DPM table construction, SMC table upload, runtime power-state changes, display-aware clock limits, fan and thermal hooks, OverDrive editing, profile modes, sensors, and ASIC power-off.

The file is hardware-facing code. Most operations either write CGS/MMIO/indirect registers or send PowerPlay SMC messages through `smum_*` helpers. It supports older PowerPlay table formats (`PP_TABLE_V0`) and newer Tonga/Polaris-style tables (`PP_TABLE_V1`), with many chip-specific branches for CI, CZ, Tonga, Fiji, Polaris10/11/12, and VegaM.

## Important APIs and Data Structures

The primary exported integration API is `smu7_init_function_pointers()`, which installs `smu7_hwmgr_funcs` into `hwmgr->hwmgr_func` and selects `pptable_funcs` or `pptable_v1_0_funcs` based on `hwmgr->pp_table_version`.

`smu7_hwmgr_funcs` is the central callback table. Important entries include:

- Lifecycle: `backend_init`, `backend_fini`, `asic_setup`, `dynamic_state_management_enable`, `dynamic_state_management_disable`, `power_off_asic`.
- State policy: `apply_state_adjust_rules`, `power_state_set`, `check_states_equal`, `get_power_state_size`, `patch_boot_state`, `get_pp_table_entry`, `get_num_of_pp_table_entries`.
- DPM controls: `force_dpm_level`, `force_clock_level`, `emit_clock_levels`, `get_sclk`, `get_mclk`, `get_sclk_od`, `set_sclk_od`, `get_mclk_od`, `set_mclk_od`, `odn_edit_dpm_table`.
- Display/DC hooks: `display_config_changed`, `check_smc_update_required_for_display_configuration`, `notify_smc_display_config_after_ps_adjustment`, `get_clock_by_type_with_latency`, `set_watermarks_for_clocks_ranges`.
- Thermal/fan/power hooks: fan get/set callbacks from SMU7 thermal helpers, `start_thermal_controller`, `stop_thermal_controller`, `get_thermal_temperature_range`, `set_power_limit`, `read_sensor`, `notify_cac_buffer_info`.
- Power gating/BACO: `powergate_uvd`, `powergate_vce`, `powergate_gfx`, `get_bamaco_support`, `get_asic_baco_state`, `set_asic_baco_state`.

The file relies on the private backend object declared in `smu7_hwmgr.h`, accessed as `(struct smu7_hwmgr *)hwmgr->backend`. Key mutable fields used here are:

- `dpm_table` and `golden_dpm_table`, holding live and baseline SCLK/MCLK/PCIe/voltage DPM levels.
- `odn_dpm_table`, holding editable OverDriveNext clock/voltage state and voltage limits.
- Voltage-control fields: `voltage_control`, `vdd_gfx_control`, `vddci_control`, `mvdd_control`, voltage tables, leakage tables, min/max PPT voltages, `vddc_phase_shed_control`.
- Runtime flags: `sclk_dpm_key_disabled`, `mclk_dpm_key_disabled`, `pcie_dpm_key_disabled`, `need_update_smu7_dpm_table`, `mclk_ignore_signal`, `pspp_notify_required`, `force_pcie_gen`, `battery_state`, `ulv_supported`, `disable_edc_leakage_controller`.
- Display state: `display_timing`, `frame_time_x2`, `last_sent_vbi_timeout`, `mclk_latency_table`.
- Thermal/power tuning: `thermal_temp_setting`, CAC/power containment flags, profile settings, AVFS and EDC leakage fields.

`struct smu7_power_state` is the hardware power-state payload used inside `struct pp_power_state`. It carries up to two hardware performance levels plus UVD/VCE/SAM clocks, display compatibility, and an SCLK threshold. Cast helpers validate `PHM_VIslands_Magic` before treating a generic `pp_hw_power_state` as SMU7-specific state.

## Control Flow

Backend initialization starts in `smu7_hwmgr_backend_init()`. It allocates `struct smu7_hwmgr`, stores it in `hwmgr->backend`, applies an SCLK quirk cap, patches selected board voltage data, and calls `smu7_init_dpm_defaults()`. Default initialization derives DPM enable masks from `hwmgr->feature_mask`, detects voltage-control mechanisms through AtomBIOS helpers, initializes profile and thermal defaults, sets PCIe performance ranges, enables power-gating caps from `adev->pg_flags`, and applies chip/board-specific feature disables.

After defaults, initialization gathers leakage voltages. EVV-capable platforms call `smu7_get_evv_voltages()`, while others call `smu7_get_elb_voltages()`. The backend then creates a small display-clock-to-VDDC dependency table, patches or completes dependency tables according to PP table version, computes max AC clock/voltage limits, copies PCIe capabilities from `adev->pm`, initializes clock step metadata, initializes thermal parameters, and optionally loads EDC leakage tables from VBIOS. Failure after allocation routes through `smu7_hwmgr_backend_fini()`.

ASIC setup runs through `smu7_setup_asic_task()`. It checks MC firmware and memory-latency mode, snapshots clock registers, determines whether VRAM is GDDR5, enables ACPI static power management, initializes UVD/VCE power-gate state, captures MC microcode version, and clears the low-SCLK interrupt threshold.

Dynamic state management enablement is orchestrated by `smu7_enable_dpm_tasks()`. The sequence is broad: enable voltage-control registers, construct voltage tables, initialize MC register tables, enable spread-spectrum/thermal protection where supported, program static-screen and display-gap parameters, program voting clients, process firmware headers, switch memory arbitration sets, create default DPM tables, initialize SMC tables, enable VR-hot interrupts, notify the SMC of display state, optionally program EDC/DIDT leakage registers, enable SCLK control, SMC voltage control, ULV, deep sleep, DIDT, DPM, CAC, power containment, power-control levels, thermal throttling, PCIe performance requests, and finally populate UMD P-state clocks.

Dynamic disablement is the reverse-ish cleanup path in `smu7_disable_dpm_tasks()`: disable thermal protection, power containment, CAC, DIDT and spread spectrum, disable thermal throttling and AVFS, stop DPM, disable deep sleep and ULV, clear voting clients, reset SMC defaults, stop SMC firmware, and force memory arbitration back to F0.

Power-state setting runs through `smu7_set_power_state_tasks()`. It detects whether requested SCLK/MCLK levels are already in the DPM tables, optionally asks ACPI for a higher PCIe link speed before the transition, freezes SCLK/MCLK DPM if tables must be updated, applies OverDrive/custom DPM levels and uploads SCLK/MCLK tables, updates AVFS, trims DPM levels to the requested power-state range, updates SCLK thresholds, unfreezes DPM, uploads SCLK/MCLK enable masks and minimum DCE voltage, notifies the SMC of display/no-display state, and finally sends any deferred PCIe downshift request.

Power-state adjustment happens earlier in `smu7_apply_state_adjust_rules()`. It caps requested clocks on DC, applies display minimum clocks, forces stable P-state clocks when requested, decides whether MCLK switching must be disabled for frame lock, multi-monitor, unsynced monitors, or too-short vblank, and adjusts the two SMU7 performance levels accordingly. Polaris/VegaM can sometimes signal no display via `mclk_ignore_signal` instead of forcing all MCLK levels.

PowerPlay table parsing has split paths. `smu7_get_pp_table_entry_v1()` parses Tonga-style state entries and dependency tables; `smu7_get_pp_table_entry_v0()` delegates older parsing through `pp_tables_get_entry()`. Both populate `struct smu7_power_state`, preserve boot/default PCIe data, and update backend PCIe performance/power-saving ranges based on performance or battery states.

DPM tables are built by `smu7_setup_default_dpm_tables()`. It resets all single DPM tables, fills SCLK/MCLK and voltage tables from either V0 dynamic state or V1 PPT dependency tables, builds the PCIe table from a PP table or hardcoded defaults, copies the result into `golden_dpm_table`, and initializes or compares OverDriveNext state if OverDrive is enabled.

Sensor and user-control paths include `smu7_read_sensor()` for SCLK, MCLK, GPU/memory load, temperature, UVD/VCE power state, package/input/average power, and VDDGFX; `smu7_emit_clock_levels()` for sysfs clock display; `smu7_force_clock_level()` and `smu7_force_dpm_level()` for manual/profile DPM constraints; `smu7_get_power_profile_mode()` and `smu7_set_power_profile_mode()` for workload profiles; and `smu7_odn_edit_dpm_table()` for OverDriveNext clock/voltage edits and commits.

## Dependencies

This file depends heavily on SMU7-specific and PowerPlay subsystems declared outside the requested source scope:

- Register access and bitfield helpers: `cgs_read_register`, `cgs_write_register`, `cgs_read_ind_register`, `cgs_write_ind_register`, `PHM_READ_FIELD`, `PHM_WRITE_FIELD`, `PHM_WRITE_INDIRECT_FIELD`, `PHM_WRITE_VFPF_INDIRECT_FIELD`.
- SMC manager helpers: `smum_send_msg_to_smc*`, `smum_get_mac_definition`, `smum_get_offsetof`, `smum_initialize_mc_reg_table`, `smum_process_firmware_header`, `smum_init_smc_table`, `smum_update_smc_table`, `smum_populate_all_graphic_levels`, `smum_populate_all_memory_levels`, `smum_update_dpm_settings`, `smum_stop_smc`.
- AtomBIOS and PP table helpers: `atomctrl_*`, `smu_atom_get_data_table`, `pp_tables_get_entry`, `get_powerplay_table_entry_v1_0`, table structs from `pptable_v1_0.h` and `process_pptables_v1_0.h`.
- Feature/capability helpers and structures from `hwmgr.h`, `hardwaremanager.h`, and process-pptable headers.
- SMU7 side modules: thermal, power tune, clock/power gating, BACO, and SMU manager headers included at the top of the file.
- DRM/AMDGPU core state: `struct amdgpu_device`, PCI IDs, display config, ACPI PCIe performance request, IRQ registration, and DC/DCE block detection.

## Integration Points

The file is integrated through the PowerPlay hardware-manager abstraction. Once `smu7_init_function_pointers()` assigns `smu7_hwmgr_funcs`, the wider driver invokes these callbacks for init, table parsing, DPM enable/disable, state transitions, fan controls, sensors, display changes, and shutdown.

The SMC firmware is the most important runtime integration point. DPM state is not merely stored locally; the file repeatedly sends SMC messages and uploads SMC tables. Fields such as `soft_regs_start`, offsets from `SMU_SoftRegisters`, and `SMU74_Discrete_DpmTable` offsets bridge local policy structures to firmware memory/register layout.

Display management is another key integration. `hwmgr->display_config` drives minimum SCLK/MCLK requirements, vblank timing decisions, watermark programming, display gap programming, VBI timeout messages, and the minimum VDDC request for DCE.

VBIOS/PowerPlay tables shape nearly all runtime limits. The backend patches leakage voltage IDs, computes AC/DC limits, builds DPM tables, initializes OverDrive ranges, and chooses PCIe performance/power-saving ranges from parsed table entries.

Thermal and fan support is shared with SMU7 thermal helper modules. This file registers thermal IRQ source IDs, forwards many callback-table entries to thermal helpers, and also owns target-temperature/fan-limit initialization from PPT data.

## Risks

The code has many hardware- and firmware-ordering dependencies. `smu7_enable_dpm_tasks()` and `smu7_disable_dpm_tasks()` rely on a precise sequence of register writes, SMC table initialization, SMC messages, and MC arbitration transitions. Reordering apparently independent calls can break display stability, voltage control, DPM startup, or shutdown.

Table bounds and index coupling are a recurring risk. Several loops assume dependency-table counts align across SCLK/MCLK/voltage/CAC tables, and some code indexes one table using counts or indices derived from another. Incorrect VBIOS tables, malformed hardcoded PP tables, or new firmware definitions can lead to wrong voltage selection or out-of-range DPM entries.

Voltage handling is safety-critical. EVV/ELB leakage IDs are patched into actual voltages, VDDGFX/VDDC lookup tables are sorted and extended, and OverDrive accepts user-provided voltages within backend min/max limits. The code contains explicit guards against 0 mV and voltages >= 2000 mV in some paths, but not every table mutation has equally strong validation.

Display-dependent MCLK switching is fragile. Decisions use monitor count, sync state, minimum vblank time, memory type, and latency tables. Wrong `mclk_ignore_signal` or too-low latency assumptions can cause flicker or missed display timing, while over-conservative behavior can unnecessarily pin memory clocks high.

Chip-specific branches and board quirks make behavior hard to generalize. Polaris, VegaM, CI, CZ, Hawaii, and specific device/subsystem IDs all have special paths. Adding new ASIC IDs or changing feature masks without checking these branches can silently enable unsupported SMC messages or miss required workarounds.

Several functions aggregate errors through `PP_ASSERT_WITH_CODE` while continuing to attempt later steps. This can preserve best-effort behavior, but it also means the first failing hardware operation is not always the final returned error, and some subsequent operations may run after an earlier failure.

## Test and Build Signals

A normal kernel build is the main compile signal for this file. Because it references many register names, message IDs, table definitions, and callback signatures, build coverage should include the AMDGPU PowerPlay code with relevant SMU7/POLARIS configuration enabled.

Runtime validation needs hardware or emulator coverage for at least these paths: backend init/fini, ASIC setup, dynamic state enable/disable, AC/DC power-state transition, display hotplug or display-config change, forced DPM levels, clock-level sysfs emission, fan-control mode changes, sensor reads, OverDrive edit/commit/restore, and ASIC power-off.

Useful negative tests include malformed or minimal VBIOS PowerPlay tables, missing display controller IP, missing voltage-control objects, disabled feature masks for SCLK/MCLK/PCIe DPM, no-display operation, multiple unsynced displays, too-short vblank, and ASICs where package-power SMC messages are unsupported.

The file contains no self-test harness. Its strongest observable signals are successful kernel compilation, no warnings from the SMU/PowerPlay init path, successful SMC DPM startup, stable clock/voltage/fan sysfs output, and absence of display flicker or hangs during state transitions.
