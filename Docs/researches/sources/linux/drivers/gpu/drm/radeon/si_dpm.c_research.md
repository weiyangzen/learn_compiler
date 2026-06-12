# Research: sources/linux/drivers/gpu/drm/radeon/si_dpm.c

## Purpose

`si_dpm.c` implements dynamic power management for Southern Islands Radeon GPUs in the kernel DRM Radeon driver. It bridges ATOM BIOS power tables, Radeon DPM policy, and the SI System Management Controller (SMC) firmware. The file parses PPLIB power states, adjusts them for display/UVD/VCE/AC/DC constraints, converts them into big-endian `SISLANDS_SMC_*` state-table structures, uploads those structures to SMC SRAM, and orchestrates SMC commands for DPM enablement, power-state switching, CAC/PowerTune, DTE, ULV, PCIe link changes, thermal alerts, and fan control.

Large static ASIC tables at the top encode per-family CAC weights, leakage/CAC configuration, PowerTune constants, and DTE filter parameters for Tahiti, Pitcairn, Verde, Oland, Hainan, and board/device variants. Runtime code selects among these tables by `rdev->family` and PCI device ID.

## Important APIs/data structures

- Public DPM lifecycle entry points: `si_dpm_init()`, `si_dpm_setup_asic()`, `si_dpm_enable()`, `si_dpm_late_enable()`, `si_dpm_disable()`, `si_dpm_pre_set_power_state()`, `si_dpm_set_power_state()`, `si_dpm_post_set_power_state()`, `si_dpm_fini()`.
- Public status/control helpers: `si_dpm_force_performance_level()`, `si_fan_ctrl_get_fan_speed_percent()`, `si_fan_ctrl_set_fan_speed_percent()`, `si_fan_ctrl_set_mode()`, `si_fan_ctrl_get_mode()`, `si_dpm_debugfs_print_current_performance_level()`, `si_dpm_get_current_sclk()`, `si_dpm_get_current_mclk()`, `si_dpm_display_configuration_changed()`.
- Exported utility helpers declared in `si_dpm.h`: `si_get_ddr3_mclk_frequency_ratio()`, `si_get_mclk_frequency_ratio()`, and `si_trim_voltage_table_to_fit_state_table()`.
- Private device state is stored in `struct si_power_info`, reached through `si_get_pi()`. Its first member is `struct ni_power_info`, preserving inherited `rv7xx`/`evergreen`/`ni` power-info layout assumptions.
- SMC-facing structures include `SISLANDS_SMC_STATETABLE`, `SISLANDS_SMC_SWSTATE`, `SISLANDS_SMC_HW_PERFORMANCE_LEVEL`, `SISLANDS_SMC_VOLTAGE_VALUE`, `SMC_SIslands_MCRegisters`, `PP_SIslands_CacConfig`, `PP_SIslands_DTE_Configuration`, `SMC_SISLANDS_SPLL_DIV_TABLE`, `PP_SIslands_PAPMParameters`, and `PP_SIslands_FanTable`.
- Radeon/BIOS-facing state uses `struct radeon_device`, `struct radeon_ps`, `struct ni_ps`, `struct rv7xx_pl`, ATOM PPLIB unions, voltage dependency tables, leakage tables, phase-shedding tables, VCE state tables, and fan/thermal policy fields under `rdev->pm.dpm`.
- Hardware access is through Radeon register macros (`RREG32`, `WREG32`, `WREG32_P`, `RREG32_SMC`, `WREG32_SMC`, `RREG32_PCIE_PORT`) and SMC helpers implemented in `si_smc.c` (`si_copy_bytes_to_smc()`, `si_read_smc_sram_dword()`, `si_write_smc_sram_dword()`, `si_send_msg_to_smc()`, `si_load_smc_ucode()`, `si_start_smc()`, `si_reset_smc()`, and clock helpers).

## Control flow

Initialization starts in `si_dpm_init()`. It allocates `struct si_power_info`, records PCIe speed capability, reads leakage voltages, patches dependency tables that reference leakage indices, loads platform and extended power-table data, parses SI PPLIB states with `si_parse_power_table()`, initializes default display-clock voltage dependency data, discovers voltage-control mechanisms, sets thresholds and feature flags, and chooses PowerTune/CAC/DTE defaults through `si_initialize_powertune_defaults()`.

ASIC setup is split into `si_dpm_setup_asic()`, which loads MC firmware, detects memory type, snapshots boot clock registers, and enables static ACPI power management. Runtime DPM enablement happens in `si_dpm_enable()`: it enables voltage control, builds voltage tables, initializes dynamic memory timing tables, enables spread spectrum and thermal protection, programs DPM response registers, uploads SMC firmware, reads firmware-header SRAM offsets, builds the base SMC state table, uploads SPLL, MC, CAC, DTE, and TDP tables, starts the SMC and DPM hardware, enables thermal throttling, starts the thermal/fan controller, and records the boot power state as current.

Power-state preparation uses `si_dpm_pre_set_power_state()`, which copies the requested state into the Niagara/Evergreen requested state and runs `si_apply_state_adjust_rules()`. That function clamps clocks and voltages to AC/DC limits, voltage dependency tables, display requirements, UVD/VCE requirements, and family/device-specific maximums. It also disables SCLK or MCLK switching under multi-display, short-vblank, UVD, or high-pixel-clock constraints.

State switching is handled by `si_dpm_set_power_state()`. The sequence disables ULV, restricts active levels, requests PCIe speed changes when needed, prepares UVD clocks, disables PowerTune/CAC, halts the SMC, uploads the converted software state, writes display watermark soft registers, uploads ULV and dynamic MC tables, programs memory timing, updates PCIe lane width soft state, resumes the SMC, switches to the uploaded SW state, applies UVD/VCE clock changes, optionally enables ULV, re-enables CAC/PowerTune, and finally updates power-control TDP limits. `si_dpm_post_set_power_state()` then commits the requested state as current.

Conversion into SMC format is centered on `si_convert_power_state_to_smc()`, `si_convert_power_level_to_smc()`, `si_populate_sclk_value()`, `si_populate_mclk_value()`, voltage population helpers, and PowerTune/SQ ramping helpers. These functions convert native driver values into SMC layout and byte order, calculate PLL parameters through ATOM BIOS services, select memory strobe and DLL settings, populate PCIe generation, voltage indices, phase shedding, CU limits, display watermarks, transition thresholds, and PowerTune metadata.

Firmware/SRAM offsets are discovered in `si_process_firmware_header()`. SRAM uploads are performed with `si_copy_bytes_to_smc()` against offsets such as `state_table_start`, `soft_regs_start`, `mc_reg_table_start`, `arb_table_start`, `cac_table_start`, `dte_table_start`, `spll_table_start`, `papm_cfg_table_start`, and `fan_table_start`.

PowerTune/CAC/DTE flow begins with selected static data in `si_initialize_powertune_defaults()`. CAC/DTE leakage tables are built by `si_initialize_smc_cac_tables()` and `si_initialize_smc_dte_tables()`, CAC hardware registers are programmed by `si_program_cac_config_registers()`, and runtime enable/disable happens through `si_enable_smc_cac()` and `si_enable_power_containment()`.

Thermal and fan flow uses `si_thermal_start_thermal_controller()`, `si_thermal_set_temperature_range()`, `si_thermal_enable_alert()`, `si_thermal_setup_fan_table()`, `si_thermal_start_smc_fan_control()`, and fan-mode helpers. Fan control can either be SMC firmware controlled or manual PWM percentage mode, with default mode saved and restored in `struct si_power_info`.

Shutdown in `si_dpm_disable()` reverses major runtime state: it stops thermal/fan control, disables ULV, clears voltage controller programming, disables thermal protection, PowerTune, CAC, spread spectrum, and thermal throttle sources, stops DPM, resets SMC defaults, stops the SMC, switches MC arbiter back to F0, and records the boot state.

## Dependencies

This file depends on Linux kernel helpers (`linux/math64.h`, `linux/pci.h`, `linux/seq_file.h`), Radeon core objects and register access from `radeon.h`, `radeon_asic.h`, `si.h`, `sid.h`, and VCE support from `vce.h`. It reuses prior-generation DPM logic and structures from `r600_dpm.h`, `rv770.h`, `evergreen.h`, `ni_dpm.h`, and `si_dpm.h`.

ATOM BIOS dependencies are extensive: clock divider queries, memory PLL divider queries, voltage-table reads, MC register table initialization, default voltage reads, leakage-voltage lookup, spread-spectrum info, platform caps, extended power tables, and PPLIB parsing. ACPI PCIe performance requests are conditionally compiled under `CONFIG_ACPI`.

SMC protocol dependencies come from `ppsmc.h` and `sislands_smc.h`, while the low-level SRAM/mailbox accessors are implemented in `si_smc.c`. Many fields are uploaded in big-endian form via `cpu_to_be16()` and `cpu_to_be32()` because the SMC memory layout is big-endian.

## Integration points

The public functions are consumed by the Radeon ASIC power-management dispatch layer for SI-family GPUs. They operate on shared `rdev->pm.dpm` state that is also maintained by common Radeon DPM code, display mode-setting code, UVD/VCE code, ACPI helpers, IRQ/thermal handling, and debugfs.

`si_smc.c` is the direct integration boundary for all SMC firmware loading, SMC SRAM reads/writes, and mailbox messages. `si_dpm.h` defines the SI-specific private state and constants used by this file and shared prototypes used elsewhere. `sid.h` supplies most register fields for DPM, clocks, memory controller, SMC, thermal, fan, and PCIe programming. `sislands_smc.h` supplies the SMC state-table ABI.

Display integration appears in `si_program_display_gap()`, `si_upload_smc_data()`, and `si_apply_state_adjust_rules()`, which use active CRTC counts, watermarks, line time, and display clock voltage dependencies. Media integration appears in UVD clock sequencing through NI helpers and VCE clock updates through `radeon_set_vce_clocks()` and `vce_v1_0_enable_mgcg()`. PCIe integration appears through link speed and lane-width management plus optional ACPI performance requests.

## Risks

The file manipulates hardware registers and firmware SRAM directly; wrong offsets, byte order, masks, or timing can leave the SMC or memory controller in a bad power state. Many operations are hardware-family and PCI-ID specific, so table selection mistakes can affect only certain boards.

SMC SRAM writes depend on firmware-header offsets and `sram_end` bounds. A bad firmware image, mismatched SMC ABI, or failed header read can break all later uploads. The conversion code is tightly coupled to SMC structure layouts from `sislands_smc.h`; structure-size or packing changes would be high risk.

Power-state adjustment has many interacting constraints: displays, vblank timing, UVD/VCE activity, AC/DC limits, voltage dependencies, leakage-index patching, phase shedding, PCIe generation, and ULV compatibility. Missing one constraint can cause underruns, hangs, thermal excursions, or invalid voltages.

Several failure paths disable optional features such as dynamic AC timing, CAC, PowerTune, SQ ramping, or SMC fan control rather than failing the whole DPM initialization. This is pragmatic but can hide degraded power behavior unless logs are inspected.

The code includes disabled `#if 0` blocks for some thermal and deep-sleep flows, indicating historical or platform-specific behavior that may not be exercised. Manual fan control refuses changes while SMC controls the fan, so user-facing fan behavior depends on correct mode transitions.

## Test/build signals

This file is built as part of the Radeon DRM driver when Radeon SI DPM support is included. Useful compile-time signals are C type checking against `struct si_power_info`, SMC table layouts, register macros, ATOM BIOS structures, and function prototypes from `si_dpm.h` and `si_smc.c`.

Runtime signals are mostly hardware and log based: DPM enable should complete without `DRM_ERROR()` messages from firmware upload, firmware-header parsing, SMC table initialization, CAC/DTE/TDP initialization, MC table upload, or state switching. Debugfs output from `si_dpm_debugfs_print_current_performance_level()` should report a valid current profile, and `si_dpm_get_current_sclk()`/`si_dpm_get_current_mclk()` should return nonzero values when DPM is active.

Thermal and fan signals include successful temperature range programming, thermal interrupt enablement, SMC fan-table upload when firmware fan control is supported, and sane percent readings from `si_fan_ctrl_get_fan_speed_percent()`. Power-state transition signals include successful SMC `PPSMC_Result_OK` responses, stable UVD/VCE clock changes, stable display watermarks during CRTC changes, and no failures from PCIe performance request fallbacks.
