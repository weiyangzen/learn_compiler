# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/iceland_smumgr.h

## Purpose

This header defines Iceland-specific private SMU manager state and helper data structures. It pairs the common SMU7 manager state with SMU71 firmware table layouts, Iceland PowerTune defaults, and driver-side memory-controller register tables.

It is consumed by `iceland_smumgr.c` and does not declare public functions.

## Important APIs/Data Structures

- `struct iceland_pt_defaults`: default PowerTune/BAPM data used to populate PM fuses and the DPM table. It contains SVI load-line fields, TDC controls, ambient thermal base, display CAC, BAPM temperature gradient, and BAPMTI resistance/capacitance arrays sized by `SMU71_DTE_ITERATIONS * SMU71_DTE_SOURCES * SMU71_DTE_SINKS`.
- `struct iceland_mc_reg_entry`: one memory-clock-bounded MC register data row, with `mclk_max` and `mc_data`.
- `struct iceland_mc_reg_table`: driver-side MC register table copied and derived from AtomBIOS/VBIOS data. It tracks register count, entry count, valid-register bitmask, per-MCLK entries, and register addresses.
- `struct iceland_smumgr`: private backend object:
  - `struct smu7_smumgr smu7_data`
  - `struct SMU71_Discrete_DpmTable smc_state_table`
  - `struct SMU71_Discrete_PmFuses power_tune_table`
  - `struct SMU71_Discrete_Ulv ulv_setting`
  - `const struct iceland_pt_defaults *power_tune_defaults`
  - `SMU71_Discrete_MCRegisters mc_regs`
  - `struct iceland_mc_reg_table mc_reg_table`

## Control Flow

The header's structures are instantiated when `iceland_smu_init` allocates `struct iceland_smumgr` and stores it as `hwmgr->smu_backend`. The implementation then stages all firmware-facing DPM, ULV, PM fuse, and MC register data in this object before copying selected regions into SMC SRAM.

PowerTune defaults are chosen by `iceland_initialize_power_tune_defaults` and then read by PM fuse and BAPM population. The MC register table is filled by `iceland_initialize_mc_reg_table`, converted into `SMU71_Discrete_MCRegisters`, and uploaded during SMC table initialization or OD-driven MCLK updates.

## Dependencies

- `smu7_smumgr.h` supplies common SMU7 state embedded in the private backend.
- `smu71_discrete.h` supplies all SMU71 firmware-facing structures and constants used for DPM tables, PM fuses, ULV settings, MC registers, and BAPM dimensions.
- `pp_endian.h` supplies endian conversion helpers used by the implementation when copying these structures to SMC memory.

## Integration Points

- `struct iceland_smumgr` is the concrete type behind `hwmgr->smu_backend` for Iceland callbacks.
- The first embedded member, `smu7_data`, stores SMC SRAM offsets discovered from the firmware header and is also used by common SMU7 helpers.
- `smc_state_table`, `power_tune_table`, `ulv_setting`, and `mc_regs` are host-side staging buffers for SMC uploads.
- `mc_reg_table` is the implementation's normalized copy of AtomBIOS MC register data; it feeds the SMC-format `mc_regs` table.
- `power_tune_defaults` connects device-ID-selected static defaults in the C file to PM fuse and DPM/BAPM table population.

## Risks

- Direct casts from `hwmgr->smu_backend` require that this exact structure was allocated for Iceland; using a wrong backend layout would corrupt state.
- Firmware-facing `SMU71_Discrete_*` layout changes require coordinated changes in the implementation's offset and upload logic.
- `validflag` is a 16-bit bitmask, so the MC register table must stay within the expected register-count assumptions.
- `mc_reg_table_entry` is bounded by `MAX_AC_TIMING_ENTRIES`; VBIOS table copying must reject oversized tables before data is staged.
- BAPMTI arrays depend on SMU71 dimension constants; any dimensional mismatch with firmware expectations would produce invalid thermal/BAPM data.

## Test/Build Signals

- A successful build with Iceland SMU manager enabled confirms visibility of SMU71, SMU7, and endian definitions.
- Runtime validation should allocate this backend, select defaults by device ID, populate and upload DPM/ULV/PM fuse tables, and initialize the MC register table without bounds assertions.
- MC register tests should cover VBIOS tables with varying register values, DDR3/GDDR5 branches, and maximum legal entry/register counts.
