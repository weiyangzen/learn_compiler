# Research: sources/linux/drivers/gpu/drm/radeon/ni_dpm.c

## Purpose

`ni_dpm.c` implements Northern Islands dynamic power management for Radeon. It parses ATOM/PPLIB power tables, builds driver and SMC power-state data, programs clock/voltage/memory timing transitions, manages CAC and power containment, controls clock-gating and PCIe Gen2 behavior, uploads SMC tables, and exposes DPM state query/debug helpers.

## Important APIs/Data Structures

- Accessors `ni_get_pi()` and `ni_get_ps()` retrieve `struct ni_power_info` and per-state `struct ni_ps`.
- Public DPM entry points include `ni_dpm_init()`, `ni_dpm_setup_asic()`, `ni_dpm_enable()`, `ni_dpm_disable()`, `ni_dpm_pre_set_power_state()`, `ni_dpm_set_power_state()`, `ni_dpm_post_set_power_state()`, `ni_dpm_fini()`, `ni_dpm_force_performance_level()`, `ni_dpm_print_power_state()`, current clock getters, and requested low/high clock getters.
- Clock and voltage conversion helpers populate `NISLANDS_SMC_STATETABLE`, `NISLANDS_SMC_SWSTATE`, `NISLANDS_SMC_HW_PERFORMANCE_LEVEL`, `NISLANDS_SMC_SCLK_VALUE`, and `NISLANDS_SMC_MCLK_VALUE`.
- Memory timing helpers maintain `struct ni_mc_reg_table` and convert ATOM MC register tables into `SMC_NIslands_MCRegisters`.
- CAC/power containment code uses `struct ni_cac_weights`, `struct ni_cac_data`, leakage lookup tables, DPM2 TDP limits, and SQ ramping values.
- Large static register sequences program default/enable/disable clock-gating for CGCG/CGLS, MGCG, and system light sleep.

## Control Flow

`ni_dpm_init()` allocates `struct ni_power_info`, initializes inherited Evergreen/RV7xx state, parses PPLIB and extended power tables, creates a display-clock voltage dependency table, patches leakage placeholders, sets default DPM tuning values, enables feature flags, selects CAC weights by device ID, and fixes missing DC limits.

`ni_dpm_setup_asic()` loads MC firmware, snapshots boot clock registers, reads arbitration registers and memory type, handles PCIe performance request capability, records current PCIe Gen2 state, and enables ACPI PM.

`ni_dpm_enable()` programs default clock-gating sequences, verifies DPM is not already enabled, constructs voltage tables, initializes dynamic AC timing tables, enables spread spectrum/thermal/display-gap/PCIe features, uploads SMC firmware, reads SMC firmware header offsets, initializes arbitration, SMC state, SPLL table, MC register table, CAC tables, hardware CAC, and TDP limits, programs response times, starts the SMC and DPM, enables SCLK/MCLK control, enables clock gating, enables thermal throttling, and records the boot power state as current.

Power-state switching runs in three phases. Pre-set copies the requested Radeon state and applies adjustment rules for DC limits, vblank limits, display constraints, blacklisted clocks, and voltage dependencies. Set-state restricts levels, changes UVD clocks before lowering SCLK, disables CAC/power containment, halts SMC, optionally notifies UVD, uploads SW and MC state tables, programs memory timing, resumes SMC, switches state, adjusts UVD clocks after raising SCLK, re-enables CAC/power containment, and updates TDP. Post-set copies requested state into current state.

Disable unwinds runtime features: clears VC/thermal/CAC/power containment/spread spectrum/throttling/PCIe Gen2, disables thermal IRQ, disables clock-gating sequences, stops DPM and SMC, resets default registers, forces memory arbitration back to F0, and records boot state.

## Dependencies

The file includes `atom.h`, `evergreen.h`, `ni_dpm.h`, `nid.h`, `r600_dpm.h`, `rv770.h`, `radeon.h`, and `radeon_asic.h`. It uses ATOM BIOS parsing, PPLIB data structures, SMC SRAM copy/read/write helpers, RV770/Cypress/BTC/Evergreen DPM helpers, fixed-point math, ACPI PCIe performance requests when configured, and `ni_mc_load_microcode()` from `ni.c`.

## Integration Points

- `ni_dpm.h` exposes the shared NI DPM data structures and cross-file helpers.
- `ni.c` calls Radeon PM setup/resume/suspend/fini paths that route into these DPM functions when PM method is DPM.
- UVD clock sequencing integrates with `radeon_set_uvd_clocks()` and UVD power-state classification.
- Dynamic PCIe Gen2 integration uses ACPI notifications and PCIe port registers.
- Memory controller timing integration pulls VBIOS MC tables and writes SMC MC register tables.
- Debugfs/current-clock helpers expose active DPM level information to diagnostics.

## Risks

- The SMC table layout depends on offsets read from firmware headers; invalid firmware or offset interpretation can corrupt SMC SRAM writes.
- Power-state conversion has many endian conversions; missing `cpu_to_be*` would break SMC consumption.
- Dynamic memory timing depends on VBIOS MC register table bounds and valid `SMC_NISLANDS_MC_REGISTER_ARRAY_SIZE`/`MAX_AC_TIMING_ENTRIES` limits.
- Vblank constraints disable memory clock switching when display timing cannot tolerate it; incorrect detection risks display glitches.
- CAC and power containment silently disable themselves on some failures, reducing power protection behavior while allowing DPM to continue.
- PCIe Gen2 enablement depends on both hardware capability bits and optional ACPI performance requests.

## Test/Build Signals

- Compile coverage validates the large SMC, PPLIB, register, and helper API surface.
- Enable-time errors are logged at each major gate: firmware upload, header processing, arbitration switch, SMC table/SPLL/MC/CAC/TDP setup, and display-change notification.
- Runtime state-switch errors identify the failing phase: performance restriction, CAC/power containment, SMC halt/resume, SW state upload, MC table upload, memory timing, state switch, or TDP update.
- Debugfs output and `ni_dpm_get_current_sclk()`/`ni_dpm_get_current_mclk()` provide observable current-performance-level signals.
