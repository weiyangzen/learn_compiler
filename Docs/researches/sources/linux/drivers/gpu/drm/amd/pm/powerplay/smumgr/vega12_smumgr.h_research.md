# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega12_smumgr.h

## Purpose
This header defines the Vega12 private SMU table backend and declares feature-control helpers for the legacy PowerPlay SMU9 path.

## Important APIs/Data Structures
- `struct smu_table_entry` stores version, size, MC address, CPU mapping, and BO handle for one firmware table.
- `struct smu_table_array` sizes its entries by SMU firmware `TABLE_COUNT`.
- `struct vega12_smumgr` contains the table array used as `hwmgr->smu_backend`.
- `SMU_FEATURES_LOW/HIGH_MASK` and shift macros split and combine 64-bit feature masks.
- `vega12_enable_smc_features` and `vega12_get_enabled_smc_features` are the public helper prototypes.

## Control Flow
The header has no runtime behavior. It defines how Vega12 table state is stored and how feature masks are encoded by the C implementation.

## Dependencies
It includes `hwmgr.h`, `vega12/smu9_driver_if.h`, and `vega12_hwmgr.h`, binding the declarations to the Vega12 hwmgr and SMU9 firmware table IDs. It also relies on AMDGPU BO and PowerPlay hwmgr type declarations from those includes.

## Integration Points
The C implementation casts `hwmgr->smu_backend` to `struct vega12_smumgr` and indexes table entries with SMU firmware `TABLE_*` constants. Other Vega12 PowerPlay code calls the declared feature helpers instead of constructing mailbox messages directly.

## Risks
The generic structure names duplicate names used in other Vega SMU manager headers, so they are safe only when headers are not combined into one translation unit. `TABLE_COUNT` changes alter the backend array size and must stay synchronized with allocation/free logic.

## Test/Build Signals
Successful compilation of `vega12_smumgr.c` and callers of the feature helpers is the main signal. Static coverage should confirm that every table index used by the implementation is less than `TABLE_COUNT`.
