# Research: sources/linux/drivers/gpu/drm/radeon/btc_dpm.c

## Purpose

`btc_dpm.c` implements dynamic power management for the Radeon BTC/Northern Islands family variants handled here: Barts, Turks, and Caicos. It programs chip-specific clock-gating register sequences, builds and uploads SMC power state tables, adjusts requested clock/voltage levels against platform constraints, manages ULV and UVD interactions, initializes memory-controller timing tables, and exposes current clock/performance information.

The file is not a standalone DPM engine. It is a BTC-specific policy and hardware-programming layer built on the older RV770/Cypress DPM helpers and on the register definitions from `btcd.h` and public prototypes/constants from `btc_dpm.h`.

## Important APIs/Data Structures

- `btc_valid_sclk[40]` is the exported ordered SCLK whitelist used by the DPM dynamic state during initialization. `btc_find_valid_clock()`, `btc_get_valid_sclk()`, and `btc_get_valid_mclk()` round requested clocks onto valid values and maximum limits.
- `btc_blacklist_clocks[]` identifies forbidden SCLK/MCLK combinations and currently bumps selected low SCLK values upward when paired with 30000 MCLK.
- `btc_get_max_clock_from_voltage_dependency_table()`, `btc_apply_voltage_dependency_rules()`, `btc_apply_voltage_delta_rules()`, `btc_skip_blacklist_clocks()`, and `btc_adjust_clock_combinations()` are reusable policy helpers exported through `btc_dpm.h`.
- Chip-specific static `u32` triplet tables, such as `barts_cgcg_cgls_default`, `turks_mgcg_enable`, and `caicos_sysls_disable`, encode register/value/mask sequences. `btc_program_mgcg_hw_sequence()` interprets each triplet as read-modify-write hardware programming.
- `RV770_SMC_STATETABLE` is populated in `btc_init_smc_table()` with voltage tables, thermal protection type, platform flags, initial/ACPI/ULV states, and then copied into SMC SRAM.
- `struct evergreen_power_info` is the BTC/Evergreen private DPM container. This file fills fields such as `ulv`, `ats`, `dynamic_ac_timing`, `memory_transition`, `pcie_performance_request`, `mc_reg_table`, and current/requested power state snapshots.
- `struct rv7xx_power_info`, `struct radeon_ps`, `struct rv7xx_ps`, and `struct rv7xx_pl` carry the low/medium/high power levels and clock/voltage values adjusted before SMC upload.
- `struct evergreen_mc_reg_table` stores memory-controller timing register addresses, per-entry data, validity masks, and low-power S0 register mappings derived from the VBIOS table.

## Control Flow

- ASIC setup enters `btc_dpm_setup_asic()`. It loads MC microcode through `ni_mc_load_microcode()`, detects memory type, reads boot clock/ARB/voltage registers, optionally advertises PCIe Gen2 capability, records PCIe Gen2 status, and enables ACPI power management.
- Driver initialization enters `btc_dpm_init()`. It allocates `struct evergreen_power_info`, parses platform and power tables, creates a display-clock voltage dependency table, sets response-time defaults, detects voltage controls, initializes DPM feature flags, assigns clock ratio/delta constraints, installs `btc_valid_sclk`, and falls back DC limits to AC limits when needed.
- Enabling DPM enters `btc_dpm_enable()`. The function applies default clock-gating tables, enables voltage/backbias/spread-spectrum/thermal features as available, programs RV770/Cypress timing and throttle parameters, enables dynamic PCIe Gen2, uploads firmware, obtains SMC table locations, initializes the BTC SMC table, optionally uploads memory-controller register tables, starts the SMC and DPM, enables SCLK/MCLK control, enables clock gating, initializes stutter mode, and records the boot state as current.
- A power-state transition starts with `btc_dpm_pre_set_power_state()`, which snapshots the requested state and calls `btc_apply_state_adjust_rules()`. That adjustment clamps DC clocks/voltages, disables MCLK switching when too many CRTCs are active or vblank is too short, enforces monotonic low/medium/high levels, skips blacklist clocks, enforces SCLK/MCLK ratio and delta rules, applies voltage dependency tables, keeps VDDC/VDDCI within delta, marks DC compatibility, and clears PCIe Gen2 flags when VDDC is too low.
- `btc_dpm_set_power_state()` performs the hardware transition. It disables ULV, restores boot ARB timing, restricts performance levels, handles PCIe link speed notifications, adjusts UVD clocks, halts the SMC, updates activity thresholds and UVD SMC soft registers, uploads the new software state and optional MC table, programs memory timing, resumes the SMC, switches to the software state, restores UVD clocks, sends after-change PCIe notifications, and conditionally enables ULV.
- `btc_dpm_post_set_power_state()` commits the requested state as current after a successful transition.
- `btc_dpm_disable()` unwinds enabled features: it clears voltage control state, disables thermal protection and dynamic PCIe Gen2, disables thermal IRQ DPM handling when relevant, disables clock gating, stops DPM, resets SMC defaults, stops the SMC, disables spread spectrum, and restores the boot power-state snapshot.
- ULV support is split across `btc_populate_ulv_state()`, `btc_disable_ulv()`, `btc_set_ulv_dram_timing()`, `btc_enable_ulv()`, and `btc_set_power_state_conditionally_enable_ulv()`. ULV only turns on when the requested low power level matches the configured ULV MCLK and VDDCI.
- Memory timing setup starts in `btc_initialize_mc_reg_table()`. It mirrors active timing registers into low-power registers, obtains an Atom MC table, copies it into the Evergreen table shape, maps S1 addresses to S0 low-power alternatives, adds special MRS/EMRS entries, computes the valid flag, and frees the temporary Atom table.
- Debug/current-clock paths read `TARGET_AND_CURRENT_PROFILE_INDEX`, map profile indices 0/1/2 to low/medium/high levels, and either print details through `seq_file` or return current/requested SCLK/MCLK values.

## Dependencies

- Local headers used directly: `btc_dpm.h`, `btcd.h`, `cypress_dpm.h`, `evergreen.h`, `r600_dpm.h`, `rv770.h`, `radeon.h`, `radeon_asic.h`, and `atom.h`.
- Kernel headers used directly: `<linux/pci.h>` and `<linux/seq_file.h>`.
- Register access depends on Radeon macros such as `RREG32`, `WREG32`, `WREG32_P`, `RREG32_PCIE_PORT`, and `WREG32_PCIE_PORT`.
- SMC interaction depends on RV770/Cypress helpers named in this file, including `rv770_send_msg_to_smc()`, `rv770_copy_bytes_to_smc()`, `rv770_upload_firmware()`, `rv770_halt_smc()`, `rv770_resume_smc()`, `rv770_set_sw_state()`, `cypress_upload_sw_state()`, `cypress_get_table_locations()`, and `cypress_populate_mc_reg_table()`.
- AtomBIOS integration is visible through `radeon_atom_get_clock_dividers()`, `radeon_atom_is_voltage_gpio()`, `radeon_atom_init_mc_reg_table()`, and `radeon_atom_set_engine_dram_timings()`.
- `btcd.h` supplies the BTC register offsets and bitfield helpers used for power management, memory-controller timing, ULV, PCIe Gen2, and current-profile reporting.

## Integration Points

- The public BTC DPM entry points are intended to be wired into the Radeon ASIC DPM function table: setup, init, fini, enable, disable, pre/set/post power state, debugfs reporting, and clock query helpers.
- `btc_dpm.h` exposes cross-file helpers for voltage dependency handling, blacklist clock adjustment, clock-combination adjustment, MCG sequence programming, UVD notification, SMC reset, and ARB register reads.
- UVD state integration occurs through `btc_set_at_for_uvd()` and `btc_notify_uvd_to_smc()`, which use `r600_is_uvd_state()` and the SMC soft register `RV770_SMC_SOFT_REGISTER_uvd_enabled`.
- PCIe Gen2 integration is handled through BIF and power-management registers: `btc_enable_bif_dynamic_pcie_gen2()` modifies `PCIE_LC_SPEED_CNTL` and `CG_BIF_REQ_AND_RSP`, while `btc_enable_dynamic_pcie_gen2()` toggles `ENABLE_GEN2PCIE` in `GENERAL_PWRMGT`.
- Display integration affects power policy because `new_active_crtc_count`, vblank duration, and current display clock can force MCLK switching off or raise required VDDC.
- Debugfs integration is through `btc_dpm_debugfs_print_current_performance_level()`, which prints the active profile and UVD clocks to a `seq_file`.

## Risks

- Hardware register programming is table-driven and family-specific. A wrong triplet, length macro, or family dispatch can silently program unrelated registers because `btc_program_mgcg_hw_sequence()` trusts the static arrays.
- Power-state adjustment mutates low/medium/high levels in place. Ordering matters: blacklist handling, ratio adjustment, voltage dependencies, and VDDC/VDDCI delta rules all interact before SMC upload.
- The `btc_valid_sclk` table contains an apparent out-of-sequence `11500` value between `110000` and `120000`. Because valid-clock selection assumes ascending values, this entry is a notable data risk.
- ULV enablement depends on low-state compatibility and on memory timing writes to ARB state 0. Enabling ULV with mismatched MCLK/VDDCI or stale ARB timing could destabilize memory behavior.
- Dynamic memory timing is treated as optional after initialization failures. If `btc_initialize_mc_reg_table()` fails, `dynamic_ac_timing` is disabled rather than making DPM init fail, so behavior changes from dynamic to static timing.
- Several operations return `-EINVAL` on SMC message failures, but many register programming helpers are void. Failures in direct MMIO programming are not locally observable.
- `btc_stop_smc()` waits on `LB_SYNC_RESET_SEL` with a timeout and then stops the SMC regardless, so timeout behavior should be considered when diagnosing shutdown hangs.

## Test/Build Signals

- Build signal: this file requires the BTC, BTCD, Cypress, Evergreen, R600, RV770, Radeon, Atom, PCI, and seq_file declarations to agree on all structs, constants, and helper prototypes.
- Initialization signal: successful `btc_dpm_init()` allocates DPM private state, parses the power tables, creates the display-clock dependency table, and sets default limits and valid clocks.
- Enable signal: successful `btc_dpm_enable()` uploads firmware, finds SMC table locations, copies the initialized SMC state table to SRAM, starts the SMC, enables SCLK/MCLK control, and records the boot state.
- Transition signal: `btc_dpm_pre_set_power_state()`, `btc_dpm_set_power_state()`, and `btc_dpm_post_set_power_state()` should move requested state through adjustment, SMC upload/switch, and current-state commit without logged `DRM_ERROR()` messages.
- Debug signal: `btc_dpm_debugfs_print_current_performance_level()` should report profile 0, 1, or 2 with matching SCLK/MCLK/VDDC/VDDCI. A profile index above 2 is treated as invalid.
- Shutdown signal: `btc_dpm_disable()` should stop DPM and SMC, reset defaults, disable clock-gating paths, and return current state to the boot power state.
