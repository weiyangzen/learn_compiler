# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/fiji_smumgr.h

## Purpose

This header defines the Fiji-specific private state used by `fiji_smumgr.c`. It bridges the common SMU7 manager state with SMU73/Fiji firmware table structures and Fiji PowerTune defaults.

It does not declare public functions. Its main role is to provide the private backend layout stored in `hwmgr->smu_backend`.

## Important APIs/Data Structures

- `struct fiji_pt_defaults`: compact set of default PowerTune and thermal/fuse parameters:
  - `SviLoadLineEn`
  - `SviLoadLineVddC`
  - `TDC_VDDC_ThrottleReleaseLimitPerc`
  - `TDC_MAWt`
  - `TdcWaterfallCtl`
  - `DTEAmbientTempBase`
- `struct fiji_smumgr`: Fiji backend object:
  - `struct smu7_smumgr smu7_data` for common SMU7 SRAM offsets and state.
  - `struct SMU73_Discrete_DpmTable smc_state_table` for the full Fiji SMC DPM table image.
  - `struct SMU73_Discrete_Ulv ulv_setting` for ultra-low-voltage state.
  - `struct SMU73_Discrete_PmFuses power_tune_table` for PM fuse data uploaded to SMC memory.
  - `const struct fiji_pt_defaults *power_tune_defaults` pointing to the selected default set.

## Control Flow

The header participates in control flow indirectly. `fiji_smu_init` allocates `struct fiji_smumgr` and assigns it to `hwmgr->smu_backend`. Later callbacks cast `hwmgr->smu_backend` back to `struct fiji_smumgr` to access common SMU7 offsets, build the `SMU73_Discrete_DpmTable`, fill PM fuses, and reference selected PowerTune defaults.

The `power_tune_defaults` pointer is assigned by `fiji_initialize_power_tune_defaults` based on PPTable CAC/DTP dataset information, then consumed by PM fuse and BAPM population helpers.

## Dependencies

- `smu73_discrete.h` supplies the SMU73 firmware-facing DPM table, ULV, and PM fuse structures.
- `smu7_smumgr.h` supplies the common SMU7 manager state embedded as `smu7_data`.
- `pp_endian.h` supplies endian conversion utilities used by the implementation when populating these structures.

## Integration Points

- `struct fiji_smumgr` is the concrete private type behind `hwmgr->smu_backend` for Fiji.
- `smu7_data` must remain first-class embedded state because common SMU7 helper callbacks and Fiji-specific code both use the SMC table offsets stored there.
- `smc_state_table`, `ulv_setting`, and `power_tune_table` are staged in host memory before being copied to SMC SRAM.
- `power_tune_defaults` connects static Fiji defaults in the implementation file to the firmware-facing PM fuse and BAPM fields.

## Risks

- Any mismatch between `SMU73_Discrete_*` structure definitions and the firmware image layout would make the implementation upload invalid SMC table data.
- Since code casts `hwmgr->smu_backend` directly to `struct fiji_smumgr`, allocation or callback dispatch with the wrong backend type would cause memory corruption.
- The defaults pointer must be initialized before PM fuse/BAPM population; otherwise the implementation would dereference an unset pointer.
- Field names in `struct fiji_pt_defaults` use mixed capitalization that mirrors existing code, so mechanical renames would require coordinated implementation changes.

## Test/Build Signals

- A successful build with Fiji SMU manager enabled confirms that the SMU73 types and common `smu7_smumgr` type are visible.
- Runtime initialization should allocate this structure, run `smu7_init`, select `power_tune_defaults`, and successfully upload DPM/PM fuse tables without invalid backend casts.
- Focused validation should exercise PPTable default selection and PM fuse population because those are the primary consumers of `struct fiji_pt_defaults`.
