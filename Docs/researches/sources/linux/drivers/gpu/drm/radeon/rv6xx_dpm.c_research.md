# Research: sources/linux/drivers/gpu/drm/radeon/rv6xx_dpm.c

## Purpose
This file implements dynamic power management for RV610/RV630/RV670-generation Radeon GPUs. It parses ATOM PowerPlay tables into RV6xx-specific power states, programs engine, memory, voltage, backbias, PCIe, spread-spectrum, thermal, and display-gap hardware registers, and provides the DPM lifecycle hooks used by the Radeon PM core.

## Important APIs/Data Structures
Key external entry points are `rv6xx_dpm_init`, `rv6xx_dpm_enable`, `rv6xx_dpm_disable`, `rv6xx_dpm_set_power_state`, `rv6xx_setup_asic`, `rv6xx_dpm_display_configuration_changed`, debug/print helpers, clock query helpers, `rv6xx_dpm_fini`, and `rv6xx_dpm_force_performance_level`. Private helpers convert `radeon_ps->ps_priv` into `struct rv6xx_ps` and `rdev->pm.dpm.priv` into `struct rv6xx_power_info`. The hardware staging area is `pi->hw`, which stores SCLK/MCLK/VDDC arrays, power-level index aliases, backbias flags, PCIe Gen2 flags, and activity thresholds.

## Control Flow
Initialization allocates `rv6xx_power_info`, reads platform caps, parses the PowerPlay table, fills response-time defaults, discovers PLL reference dividers, voltage GPIO support, spread-spectrum availability, dynamic PCIe Gen2, thermal protection, and display-gap defaults. Enabling DPM rejects already-active dynamic PM, configures optional backbias and spread spectrum, programs timing constants, voltage response, clock stepping tables, power levels, voltage GPIO pins, activity thresholds, thermal throttling, and finally starts R600 DPM. State switching first moves to a safe low/transition state, optionally steps software voltage and backbias, disables dynamic voltage/backbias during the unsafe portion, updates stepping tables for the new state, re-enables allowed levels, and updates UVD clocks before or after the engine clock depending on direction. Disabling reverses the active controls, waits for low power, turns off optional thermal, spread-spectrum, PCIe Gen2, and clock gating paths, and stops DPM.

## Dependencies
The file depends on Radeon core objects and register helpers from `radeon.h`, ASIC callbacks from `radeon_asic.h`, RV6xx register definitions from `rv6xxd.h`, shared R600 DPM helpers/constants from `r600_dpm.h`, RV6xx state definitions from `rv6xx_dpm.h`, and ATOM BIOS parsing and voltage/PLL helpers from `atom.h`. It also writes PCIe indirect registers and uses Linux `seq_file` for debugfs output.

## Integration Points
The Radeon PM core calls these hooks through ASIC-specific DPM function tables. Power states are stored in `rdev->pm.dpm.ps`, `boot_ps`, `uvd_ps`, `requested_ps`, and `current_ps`. The code integrates with ATOM BIOS for clock dividers, DRAM timings, voltages, spread-spectrum data, and PowerPlay state tables; with R600 helper routines for power-level register programming; with IRQ/thermal handling through `rdev->irq.dpm_thermal`; and with UVD clock programming through `radeon_set_uvd_clocks`.

## Risks
The source has several fragile hardware-sequencing areas: voltage and backbias changes must be ordered around clock transitions; PCIe Gen2 forcing can destabilize links if capability detection is wrong; spread-spectrum calculations divide by BIOS-provided rates and reference dividers; and memory timing/refresh programming depends on register-derived DRAM geometry. The checked source also contains suspicious code patterns, including assignment of `low_vddc_index` apparently writing `medium_vddc_index` in one branch, a duplicated `rv6xx_enable_l0s` call in `rv6xx_setup_asic`, and some error paths in init that return without freeing earlier allocations.

## Test/Build Signals
Build coverage should compile this file with the Radeon DRM driver and catch missing register macros or prototypes. Runtime signals are DPM enable/disable success, debugfs current performance-level output, correct clock readings from `rv6xx_dpm_get_current_sclk/mclk`, stable suspend/resume and UVD clock changes, no thermal IRQ regressions, and no GPU hangs while switching between low/medium/high power states.
