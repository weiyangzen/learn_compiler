# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/ci_smumgr.h

## Purpose

`ci_smumgr.h` declares the private data structures used by the CI SMU manager implementation. It defines Southern Islands/CI-era DPM count constants, PowerTune defaults, memory-controller register table staging types, and the `struct ci_smumgr` backend object stored in `pp_hwmgr::smu_backend`.

The header is not a public SMU API. It is the local state contract for `ci_smumgr.c`.

## Important APIs and Data Structures

There are no function prototypes. Important constants are:

- `SMU__NUM_SCLK_DPM_STATE` set to 8.
- `SMU__NUM_MCLK_DPM_LEVELS` set to 6.
- `SMU__NUM_LCLK_DPM_LEVELS` set to 8.
- `SMU__NUM_PCIE_DPM_LEVELS` set to 8.

Important structures:

- `struct ci_pt_defaults` stores per-ASIC PowerTune defaults: SVI load-line values, TDC throttle release and MAWt settings, TDC waterfall control, DTE ambient base, display CAC, BAPM temperature gradient, and BAPM thermal impedance tables.
- `struct ci_mc_reg_entry` stores one memory-clock ceiling and the corresponding memory-controller register data array.
- `struct ci_mc_reg_table` stores the host-side MC register table copied from AtomBIOS: number of register addresses, number of timing entries, valid-register bitmask, per-entry data, and SMC register-address pairs.
- `struct ci_smumgr` stores SMC SRAM offsets discovered from firmware headers, the local `SMU7_Discrete_DpmTable`, PowerTune fuse table, selected default table, SMC-formatted MC registers, and host-side MC register staging table.

## Control Flow

This header does not implement control flow, but its fields show the CI SMU manager lifecycle:

1. `ci_smu_init()` allocates `struct ci_smumgr` and stores it as the SMU backend.
2. Firmware-header processing fills offsets such as `dpm_table_start`, `soft_regs_start`, `mc_reg_table_start`, `fan_table_start`, and `arb_table_start`.
3. Table initialization fills `smc_state_table`, `power_tune_table`, and MC register tables.
4. Upload paths copy those local tables into SMC SRAM at the discovered offsets.
5. Runtime update paths reuse cached `smc_state_table` and MC register data to update selected fields.

## Dependencies

The header includes `smu7_discrete.h`, `pp_endian.h`, and `ppatomctrl.h`. Those headers provide the firmware-visible SMU7 discrete table layouts, endian conversion helpers, and AtomBIOS MC register table types.

It depends on constants such as `SMU7_DTE_ITERATIONS`, `SMU7_DTE_SOURCES`, `SMU7_DTE_SINKS`, `SMU7_DISCRETE_MC_REGISTER_ARRAY_SIZE`, and `MAX_AC_TIMING_ENTRIES`.

The structure definitions are consumed directly by `ci_smumgr.c`.

## Integration Points

`struct ci_smumgr` integrates generic `pp_hwmgr` state with CI-specific SMC firmware memory. Generic SMU wrapper functions eventually dispatch into CI callbacks that cast `hwmgr->smu_backend` to this type.

`ci_pt_defaults` integrates device-ID-specific policy with PowerTune fuse/table programming.

`ci_mc_reg_table` integrates AtomBIOS memory-timing data with SMC MC register table upload. It provides the staging area where CI-specific low-power register mappings and special registers are added before conversion to `SMU7_Discrete_MCRegisters`.

## Risks

The fixed DPM count constants and MC register array sizes must match the SMU7 discrete firmware structures. Any mismatch can cause truncated table uploads or out-of-bounds population in the implementation.

`validflag` is a 16-bit bitmask while MC register arrays can be larger than 16 entries depending on included constants. The implementation must ensure only representable entries are treated as valid or extend the flag type if needed.

The backend stores firmware SRAM offsets as raw 32-bit addresses. They are meaningful only after successful firmware-header processing, so callers must not use table upload paths before those fields are initialized.

PowerTune defaults are selected by device ID in the C file. If a new CI-family device ID is not mapped, it falls through to the Bonaire defaults.

## Test and Build Signals

Build validation should catch missing SMU7 discrete fields, AtomBIOS type changes, and struct member mismatches in `ci_smumgr.c`.

Runtime signals include successful allocation/free of `ci_smumgr`, firmware-header offset discovery, DPM table upload, PowerTune fuse upload, fan table setup, and MC register table initialization from AtomBIOS data.

Focused validation should cover multiple supported CI/Hawaii/Bonaire/Saturn device IDs, GDDR5 and DDR3 memory paths, valid and invalid AtomBIOS MC table sizes, and runtime DPM profile updates that touch cached table fields.
