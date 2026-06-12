# Research: sources/linux/drivers/gpu/drm/radeon/kv_dpm.c

## Purpose

`kv_dpm.c` implements dynamic power management for Kaveri-family Radeon APUs, including Kaveri, Kabini, and Mullins-specific branches. It builds SMU firmware DPM tables from BIOS/ATOM power data, uploads graphics and media clock/voltage levels to SMC SRAM, enables/disables DPM features, handles power-state transitions, performs media block power gating, and reports current performance state.

The file is the high-level policy layer for the data structures in `kv_dpm.h`; it delegates actual SMC message and SRAM operations to `kv_smc.c`.

## Important APIs/Data Structures

- Entry points exported to the Radeon DPM framework include `kv_dpm_init()`, `kv_dpm_enable()`, `kv_dpm_late_enable()`, `kv_dpm_disable()`, `kv_dpm_force_performance_level()`, `kv_dpm_pre_set_power_state()`, `kv_dpm_set_power_state()`, `kv_dpm_post_set_power_state()`, `kv_dpm_setup_asic()`, `kv_dpm_fini()`, `kv_dpm_get_current_sclk()`, `kv_dpm_get_current_mclk()`, `kv_dpm_get_sclk()`, `kv_dpm_get_mclk()`, and debug/print helpers.
- `kv_get_pi()` and `kv_get_ps()` unwrap `rdev->pm.dpm.priv` and `radeon_ps.ps_priv` into `struct kv_power_info` and `struct kv_ps`.
- `didt_config_kv[]` is a table of DIDT register-field writes consumed by `kv_program_pt_config_registers()` and `kv_enable_didt()`.
- Graphics DPM state is stored in `pi->graphics_level[]`, `graphics_dpm_level_count`, `graphics_boot_level`, `lowest_valid`, and `highest_valid`.
- Media DPM state is stored in `uvd_level[]`, `vce_level[]`, `samu_level[]`, `acp_level[]`, corresponding level counts, boot levels, and intervals.
- BIOS/system information is stored in `pi->sys_info`, populated from ATOM integrated-system info and power-play tables.
- Capability and policy booleans include `enable_dpm`, `enable_nb_dpm`, `enable_auto_thermal_throttling`, `bapm_enable`, `caps_uvd_pg`, `caps_uvd_dpm`, `caps_enable_dfs_bypass`, `caps_stable_p_state`, `caps_cac`, and DIDT ramping caps.

## Control Flow

Initialization starts in `kv_dpm_init()`. It allocates `struct kv_power_info`, gathers platform and extended power tables, initializes activity thresholds and feature caps, sets `sram_end`, applies the ASRock NB-DPM quirk, chooses BAPM behavior from `radeon_bapm`, parses integrated system info, converts voltage table entries, constructs the boot power level, parses the PowerPlay table into `radeon_ps` plus `kv_ps` objects, and finally enables the software DPM flag.

ASIC setup is separate. `kv_dpm_setup_asic()` takes SMU control and initializes cached power-gate and SCLK-throttle state.

`kv_dpm_enable()` is the main firmware bring-up path:

1. Read firmware-header offsets for the DPM table and soft registers.
2. Initialize FPS limits, graphics levels, boot level, and DFS bypass settings.
3. Upload graphics DPM settings and populate/upload UVD, VCE, SAMU, and ACP tables.
4. Program voltage-control, start activity monitoring, enable thermal throttling, voltage scaling, intervals, boot state, ULV, and DPM.
5. Optionally enable DIDT and CAC.
6. Reset ACP boot-level tracking, disable BAPM initially, and cache the boot power state as current.

`kv_dpm_late_enable()` enables thermal interrupts when supported and powers down unused ACP, SAMU, VCE, and UVD blocks. `kv_dpm_disable()` reverses the path: disable BAPM/NB DPM, power blocks up, disable CAC/DIDT/ULV/DPM/thermal interrupt, clear voltage-control, reset activity monitoring, and release SMU control.

Power-state transitions use three stages. `kv_dpm_pre_set_power_state()` copies the requested state and applies adjustment rules for VCE activity, stable P-state, high-voltage limits, battery classification, and NB policy. `kv_dpm_set_power_state()` updates BAPM, valid SCLK range, DFS bypass settings, deep-sleep dividers, NBPS fields, DPM table contents, enabled masks, VCE DPM, ACP boot level, SCLK throttle threshold, and NB DPM. Kabini/Mullins use forced-lowest sequencing; other families freeze/unfreeze SCLK DPM around table upload. `kv_dpm_post_set_power_state()` makes the requested state current.

Media power-gating functions maintain cached gate booleans, update boot levels and enabled masks, and send SMU power messages. UVD additionally stops/starts UVD and updates clock gating; VCE resumes/starts on power-on and toggles CG around encode activity; ACP power gating is skipped for Kabini and Mullins.

## Dependencies

- Kernel headers: `<linux/pci.h>` and `<linux/seq_file.h>`.
- Local Radeon headers: `cikd.h`, `kv_dpm.h`, `r600_dpm.h`, `radeon.h`, and `radeon_asic.h`.
- SMC helpers from `kv_smc.c`: message send, SRAM read, SRAM copy, DPM enable, BAPM enable, and enabled-mask query.
- ATOM BIOS helpers and structures accessed through macros and functions such as `GetIndexIntoMasterTable`, `atom_parse_data_header`, `radeon_atom_get_clock_dividers`, and PowerPlay/IntegratedSystemInfo structures.
- Shared DPM helpers from nearby Radeon code: `r600_get_platform_caps()`, `r600_parse_extended_power_table()`, `r600_free_extended_power_table()`, `r600_is_internal_thermal_sensor()`, class/cap print helpers, Sumo mapping helpers, `sumo_take_smu_control()`, and `sumo_get_sleep_divider_from_id()`.
- Media/clock-gating integration functions include `uvd_v1_0_stop()`, `uvd_v1_0_start()`, `uvd_v4_2_resume()`, `vce_v2_0_resume()`, `vce_v1_0_start()`, and externally declared `cik_update_cg()`, `cik_enter_rlc_safe_mode()`, and `cik_exit_rlc_safe_mode()`.

## Integration Points

- Radeon core stores this driver's private object at `rdev->pm.dpm.priv` and stores per-state `struct kv_ps` at `radeon_ps.ps_priv`.
- SMU firmware integration is through `SMU7_Fusion_DpmTable` offsets. The code writes specific fields such as `GraphicsLevel`, `GraphicsDpmLevelCount`, media level arrays, boot levels, intervals, and throttle/voltage-control flags.
- ATOM BIOS integration supplies boot clocks, voltage mappings, NB clocks, HTC limits, PowerPlay states, UVD/VCE/SAMU/ACP dependency tables, and max clock/voltage limits.
- Interrupt and thermal integration uses `CG_THERMAL_INT_CTRL`, DPM thermal bounds, and internal thermal sensor checks.
- Debugfs and diagnostic integration uses `seq_file` and `printk` to expose current SCLK/VDDC, media gate state, and decoded power-state contents.
- Media subsystem integration is visible through UVD/VCE resume/start/stop calls and clock-gating toggles tied to power-gate state.

## Risks

- Many paths assume BIOS tables are well-formed. PowerPlay parsing can leak already allocated per-state `kv_ps` objects on some later errors, and index/count validation is uneven.
- SMU SRAM writes depend on firmware offsets discovered at runtime. Bad firmware-header values or struct-layout drift can corrupt unrelated SMC memory despite the top-level `sram_end` check.
- Several branches contain placeholder comments or questionable constants, such as fixed minimum SCLK values, ACP boot-level selection with `clk >= 0`, disabled VCE/SAMU/ACP PG caps, and `caps_fps = false`.
- Power-state transition sequencing is hardware-sensitive. Changing freeze/force/upload/enabled-mask order can cause hangs or incorrect clocks.
- `kv_apply_state_adjust_rules()` and valid-range calculations assume nonempty SCLK dependency or mapping tables and valid `num_levels`.
- Family-specific differences are scattered across branches for Kabini/Mullins versus other Kaveri APUs; adding a new family requires auditing all such branches.
- Feature booleans are both capabilities and policy switches. Incorrect initialization can silently skip required firmware messages or enable unsupported behavior.

## Test/Build Signals

- Build signal: this file should compile only when all Radeon, ATOM, Sumo/SMU, media, and CIK register dependencies are available.
- Init signal: `kv_dpm_init()` returning zero means platform caps, extended power table, integrated system info, voltage patching, boot-state construction, and PowerPlay parsing succeeded.
- Enable signal: `kv_dpm_enable()` logs distinct `DRM_ERROR()` messages for firmware-header, boot-state, upload, media table, thermal, voltage, interval, ULV, DIDT, CAC, and BAPM failures.
- Runtime signal: debugfs current performance output should show a valid DPM profile, SCLK, VDDC, and UVD/VCE gate states; current SCLK should return zero only for invalid firmware profile indexes.
- Transition signal: forcing high/low/auto and switching between battery, VCE-active, and ordinary states should update enabled masks without SMC errors.
- Power-gating signal: late enable should gate unused blocks, and VCE/UVD activity should power blocks back up and update firmware DPM masks.
