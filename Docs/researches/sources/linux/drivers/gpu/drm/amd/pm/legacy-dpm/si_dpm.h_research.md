# Research: sources/linux/drivers/gpu/drm/amd/pm/legacy-dpm/si_dpm.h

## Purpose

`si_dpm.h` is the Southern Islands legacy DPM private state header. It collects hardware constants, SMC tuning defaults, memory-controller table limits, power-state structures, leakage/CAC/DTE data, ULV configuration, and the top-level `struct si_power_info` used by the SI legacy power-management implementation.

## Important APIs/data structures

- `extern const struct amdgpu_ip_block_version si_smu_ip_block` exposes the SI SMU IP block to the AMDGPU IP framework.
- `enum si_pcie_gen`, `struct rv7xx_pl`, and `struct si_ps` model per-level clocks, voltages, flags, and PCIe generation for software power states.
- `struct rv7xx_power_info`, `struct evergreen_power_info`, `struct ni_power_info`, and `struct si_power_info` form an embedded inheritance chain; comments require each parent-like structure to remain first so generic legacy code can cast safely.
- `struct si_mc_reg_table`, `struct si_clock_registers`, and the SMC scratch structures cache register programming data that is later translated into firmware tables.
- `struct si_powertune_data`, `struct si_dyn_powertune_data`, `struct si_dte_data`, and `struct si_ulv_param` store power containment, leakage, digital temperature estimator, and ultra-low-voltage policy data.

## Control flow

This header has no executable control flow. It defines the state schema consumed by SI DPM initialization, power-state construction, firmware table population, and runtime transitions. Callers populate `struct si_power_info`, derive `struct si_ps` requested/current states, serialize SMC-facing structs from `sislands_smc.h`, then use offsets in `si_power_info` to write SMC SRAM tables.

## Dependencies

The header includes `amdgpu_atombios.h` for AtomBIOS voltage/table types and `sislands_smc.h` for packed firmware table definitions and SMC array sizes. It depends on AMDGPU kernel integer types and on legacy powerplay/DPM code honoring the embedded layout of the rv7xx/evergreen/ni/SI power-info chain.

## Integration points

The main integration point is the legacy SI DPM backend, which uses these structures to bridge AtomBIOS power tables, software DPM levels, memory timing tables, voltage lookup tables, fan policy, CAC/PowerTune data, and SMC SRAM offsets. The file also links SI DPM into the AMDGPU IP block layer through `si_smu_ip_block`.

## Risks

The embedded structure layout is fragile: moving `rv7xx`, `eg`, or `ni` away from the first field would break code that treats derived power-info structs as base structs. Many constants encode hardware and firmware contracts; incorrect sizes, slots, masks, or default timing values can cause bad voltage/clocks, unstable memory timing, or failed SMC table parsing. The file mixes SI-specific and older RV7xx/Evergreen/Northern Islands naming, increasing the risk of applying defaults to the wrong ASIC generation.

## Test/build signals

Build coverage comes from compiling the legacy SI DPM/SMU code that includes this header. Strong runtime signals include successful SI SMU initialization, SMC table upload, DPM state switching, stable PCIe generation selection, fan control, thermal limits, and memory-clock transitions on Southern Islands hardware.
