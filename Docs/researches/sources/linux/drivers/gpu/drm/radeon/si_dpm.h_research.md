# Research: sources/linux/drivers/gpu/drm/radeon/si_dpm.h

## Purpose

`si_dpm.h` defines the Southern Islands DPM private data model and constants used by `si_dpm.c` and related Radeon power-management code. It extends Northern Islands DPM state with SI-specific SMC table scratch buffers, CAC/PowerTune/DTE configuration, voltage/leakage data, memory-controller register tables, ULV parameters, PCIe generation state, SVI2 GPIO metadata, and fan-control bookkeeping.

The header is not a generic register map. Its role is to describe the SI DPM software state that connects Radeon driver policy to the SI SMC firmware ABI from `sislands_smc.h`.

## Important APIs/data structures

- `enum si_cac_config_reg_type` classifies CAC configuration writes as direct MMIO (`SISLANDS_CACCONFIG_MMR`) or SMC clock-generator indirect space (`SISLANDS_CACCONFIG_CGIND`).
- `struct si_cac_config_reg` describes one CAC register-field programming operation: offset, mask, shift, value, and register-space type. Arrays of this structure in `si_dpm.c` end with an `offset` sentinel of `0xFFFFFFFF`.
- `struct si_powertune_data` stores static per-ASIC PowerTune defaults: CAC window, long-term average settings, leakage coefficients, fixed temperature coefficient, DC CAC levels, operating temperature, and default enablement.
- `struct si_dyn_powertune_data` stores runtime PowerTune/CAC values derived from board data and hardware state: leakage, minimum leakage temperature, CAC window time, long-term average values, DC power value, and UVD PowerTune disable policy.
- `struct si_dte_data` stores DTE filter and temperature-dependent arrays used to initialize SMC DTE tables.
- `struct si_clock_registers` snapshots boot SCLK/MPLL/DLL register values so SMC state tables can start from known register programming.
- `struct si_mc_reg_entry` and `struct si_mc_reg_table` represent memory-controller timing/register data copied from ATOM BIOS and later converted into `SMC_SIslands_MCRegisters`.
- `struct si_leakage_voltage_entry` and `struct si_leakage_voltage` map ATOM leakage indices to real VDDC values.
- `struct si_ulv_param` stores Ultra Low Voltage support and its power level, SMC register values, voltage delay, and lane-width policy.
- `struct si_power_info` is the central SI DPM private object. Its first member is `struct ni_power_info ni`, followed by SI-specific fields.
- Public helper prototypes: `si_get_ddr3_mclk_frequency_ratio()`, `si_get_mclk_frequency_ratio()`, and `si_trim_voltage_table_to_fit_state_table()`.

Key constants define SMC state-table slots, memory-controller table slots, maximum hardware power levels, leakage index ranges, and DPM2/PowerTune defaults such as pulse skip, safe TDP percentage, SQ ramp values, and ULV default register programming.

## Control flow

The header participates in control flow by defining the data layout that `si_dpm.c` fills progressively. `si_dpm_init()` allocates `struct si_power_info` and stores it in `rdev->pm.dpm.priv`. Because `struct ni_power_info` is first, common NI/Evergreen/RV7xx helpers can access inherited state through casts or helper accessors.

During initialization, `si_initialize_powertune_defaults()` selects static `si_cac_config_reg`, `si_powertune_data`, and `si_dte_data` instances and stores pointers or copies in `struct si_power_info`. SMC firmware-header parsing then fills SRAM offsets such as `state_table_start`, `soft_regs_start`, `mc_reg_table_start`, `cac_table_start`, `dte_table_start`, `spll_table_start`, `papm_cfg_table_start`, and `fan_table_start`.

Runtime DPM conversion fills scratch SMC structures inside `struct si_power_info`: `smc_mc_reg_table`, `smc_statetable`, and `papm_parm`. These scratch buffers are converted to SMC byte order and uploaded with SI SMC SRAM helpers.

Fan and voltage state fields are used across enable, disable, thermal, and manual fan-control paths. PCIe generation fields track boot, ACPI, force, and system-supported link speeds during state changes.

## Dependencies

The header includes `ni_dpm.h` for inherited Radeon DPM structures and `sislands_smc.h` for SMC firmware table definitions and array sizes. It depends on Radeon core types such as `struct radeon_device`, `struct atom_voltage_table`, `struct rv7xx_pl`, and `enum radeon_pcie_gen` through included headers.

Many constants in this header are meaningful only with the SMC ABI and register definitions used by `si_dpm.c`. The maximum sizes for MC register arrays, DTE arrays, and SMC table entries come from `sislands_smc.h` and NI/RV7xx DPM headers.

## Integration points

`si_dpm.c` is the primary consumer and owner of nearly every field. Other Radeon power-management code sees this state through `rdev->pm.dpm.priv` and inherited `ni_power_info` layout. The prototypes at the bottom expose memory-clock ratio and voltage-table trimming helpers to other compilation units that need SI-specific calculations.

The SMC table scratch fields integrate with `si_smc.c` indirectly: `si_dpm.c` converts these structures and writes them to SRAM using SMC accessors. The voltage tables integrate with ATOM BIOS voltage parsing, while `si_mc_reg_table` integrates with ATOM memory-controller register-table parsing and runtime dynamic memory timing.

## Risks

The most important structural invariant is that `struct ni_power_info ni` must remain the first member of `struct si_power_info`; comments explicitly state this. Moving it would break helper access patterns that treat SI power info as inherited NI/Evergreen/RV7xx state.

Array-size constants are tied to SMC firmware expectations. Increasing table fill counts in code without matching these sizes risks overflow or rejected SMC uploads. Conversely, changing SMC ABI definitions without updating this header can silently corrupt uploaded tables.

The header stores pointers to static CAC/PowerTune/DTE tables chosen in `si_dpm.c`; consumers must ensure they are initialized before feature setup uses them. Several booleans represent hardware feature enablement and runtime fallback state, so partially initialized or stale flags can cause incorrect power behavior.

## Test/build signals

Compile-time signals include successful inclusion with `ni_dpm.h` and `sislands_smc.h`, correct visibility of Radeon voltage and PCIe types, and absence of structure-size or missing-field errors in `si_dpm.c`.

Runtime validation is indirect: successful `si_dpm_init()` allocation and setup, valid SRAM offsets after firmware-header parsing, correct SMC table uploads using `smc_mc_reg_table` and `smc_statetable`, and sane fan/thermal behavior using the fan fields. Any build or runtime mismatch around `SISLANDS_MAX_HARDWARE_POWERLEVELS`, MC register array sizes, or DTE array sizes is a signal to inspect this header against the SMC ABI.
