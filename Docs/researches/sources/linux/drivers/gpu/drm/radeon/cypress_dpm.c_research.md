# Research: sources/linux/drivers/gpu/drm/radeon/cypress_dpm.c

## Purpose

This file implements Dynamic Power Management support for Evergreen/Cypress-era Radeon GPUs. It programs clock gating, PCIe Gen2 behavior, spread spectrum, voltage tables, SMC state tables, memory-controller timing tables, display-gap policy, and power-state transitions around the RV770-style SMC interface adapted for Evergreen hardware.

## Important APIs/Data Structures

- Public DPM entry points include `cypress_dpm_init`, `cypress_dpm_enable`, `cypress_dpm_disable`, `cypress_dpm_set_power_state`, `cypress_dpm_setup_asic`, `cypress_dpm_display_configuration_changed`, `cypress_dpm_fini`, and `cypress_dpm_vblank_too_short`.
- SMC conversion helpers include `cypress_convert_power_level_to_smc`, `cypress_upload_sw_state`, `cypress_upload_mc_reg_table`, `cypress_populate_smc_initial_state`, `cypress_populate_smc_acpi_state`, `cypress_populate_smc_voltage_tables`, and `cypress_get_table_locations`.
- Hardware programming helpers manage `GENERAL_PWRMGT`, `SCLK_PWRMGT_CNTL`, `MCLK_PWRMGT_CNTL`, `MC_SEQ_*`, `CG_*`, PCIe port registers, and SMC SRAM through `RREG32`, `WREG32`, `WREG32_P`, `RREG32_PCIE_PORT`, and `rv770_copy_bytes_to_smc`.
- The file consumes `struct evergreen_power_info`, `struct rv7xx_power_info`, `struct radeon_ps`, `struct rv7xx_ps`, `RV770_SMC_STATETABLE`, `RV770_SMC_SWSTATE`, and `SMC_Evergreen_MCRegisters`.

## Control Flow

Initialization starts in `cypress_dpm_init`. It allocates `struct evergreen_power_info`, attaches it to `rdev->pm.dpm.priv`, parses platform and power tables, discovers voltage GPIO capability, sets default thresholds and feature flags, chooses clock-gating defaults by chip family, and records the Cypress SMC SRAM limit.

ASIC setup in `cypress_dpm_setup_asic` snapshots clock and voltage registers, detects memory and PCIe capabilities, optionally advertises Gen2 capability through ACPI, and enables ACPI power management.

Enablement in `cypress_dpm_enable` is the longest bring-up path. It validates that DPM is not already active, enables voltage and MVDD handling, builds voltage tables, initializes dynamic AC memory timing if available, enables backbias, spread spectrum, thermal protection, display-gap programming, dynamic PCIe Gen2, uploads SMC firmware, locates SMC tables, uploads initial SMC state and memory-register tables, programs response times, starts the SMC, enables SCLK/MCLK control, starts DPM, enables clock gating, and enables thermal auto-throttling.

Power-state changes in `cypress_dpm_set_power_state` restrict performance levels, request PCIe link-speed changes before upward transitions, update UVD clocks, halt the SMC, upload the new software state and optional MC register table, program memory timing, resume the SMC, request the SMC switch, update UVD clocks afterward, and request PCIe downshifts after the transition.

Disablement in `cypress_dpm_disable` unwinds active hardware controls: it clears voltage control, disables thermal protection and dynamic PCIe Gen2, turns off DPM thermal IRQs when relevant, disables clock gating, stops DPM and the SMC, disables spread spectrum, restores MC sequencer state for dynamic AC timing, and resets SMIO status.

## Dependencies

- Linux PCI support through `<linux/pci.h>`.
- Radeon driver headers: `atom.h`, `cypress_dpm.h`, `evergreen.h`, `evergreend.h`, `r600_dpm.h`, `rv770.h`, `radeon.h`, and `radeon_asic.h`.
- AtomBIOS helpers for clock dividers, voltage tables, memory information, spread-spectrum data, AC timing, and power-table parsing.
- RV770/RV740/RV730 helper layers for SMC messaging, SMC SRAM copies, firmware upload, PLL values, voltage SMIO, thermal protection, memory timing, and DPM state switching.
- Optional ACPI integration under `CONFIG_ACPI` for PCIe performance requests and device-ready notification.

## Integration Points

- Hooks into the Radeon DPM core through the `cypress_dpm_*` functions that initialize, enable, disable, switch, and free the private DPM state.
- Integrates with the SMC firmware ABI by constructing big-endian state, voltage, and MC-register tables at offsets read from the firmware header.
- Integrates with display management through display-gap registers, active CRTC counts, vblank waiting during MC sequencing, and `cypress_dpm_display_configuration_changed`.
- Integrates with PCIe link management via direct PCIe port register programming and optional ACPI performance requests.
- Integrates with UVD by bracketing state changes with RV770 UVD clock hooks and disabling some memory stutter behavior while UVD is enabled.

## Risks

- SMC table layout and endian conversion are fragile. Wrong offsets, sizes, or missing `cpu_to_be*` conversion can make firmware consume invalid state.
- Dynamic AC timing manipulates MC sequencer state around vblank and idle waits. Timeout, channel-count, or family-selection mistakes can produce display corruption or memory instability.
- Voltage table trimming and voltage lookup choose the first table entry greater than or equal to the requested voltage. Bad AtomBIOS tables or threshold mistakes can select invalid regulator steps.
- PCIe Gen2 transitions combine hardware register writes with ACPI requests. Incorrect sequencing can leave the link at the wrong speed or advertise unsupported capability.
- Many feature flags are chip-family and memory-type dependent. Enabling GDDR5 strobe, EDC, DLL, clock gating, or backbias paths on the wrong device can destabilize hardware.
- Error paths during enablement generally return after partial programming. Callers need higher-level cleanup if a late SMC upload or start step fails.

## Test/Build Signals

- Build signal: this file must compile with the Evergreen, RV770, AtomBIOS, and Radeon DPM headers that define all register masks, SMC structs, and helper functions.
- Bring-up signal: `cypress_dpm_enable` should complete without the `DRM_ERROR` messages for voltage table construction, firmware upload, table-location lookup, SMC table initialization, MC table upload, or display notification.
- State-switch signal: `cypress_dpm_set_power_state` should complete without failures from SMC halt/resume, software-state upload, MC-table upload, or `rv770_set_sw_state`.
- Hardware behavior signal: display remains stable across vblank-aware memory transitions, PCIe link speed changes only as requested, and thermal auto-throttling remains active when thermal support exists.
- Regression signal: `cypress_dpm_vblank_too_short` guards GDDR5 memory switching when vblank is under the hard-coded 450-unit limit, so display-mode changes should exercise this condition.
