# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega10_smumgr.h

## Purpose
This header declares the private Vega10 SMU manager table container and the feature-control APIs shared with other Vega10 PowerPlay code.

## Important APIs/Data Structures
- `MAX_SMU_TABLE` fixes the local table-entry array size at five entries.
- `struct smu_table_entry` stores driver table metadata: version, size, firmware table ID, MC address, CPU pointer, and `amdgpu_bo` handle.
- `struct smu_table_array` groups all local SMU table entries.
- `struct vega10_smumgr` is the private backend stored in `hwmgr->smu_backend`.
- `vega10_enable_smc_features` and `vega10_get_enabled_smc_features` are exported prototypes for feature control/status.

## Control Flow
There is no executable control flow in the header. It defines the storage contract used by `vega10_smumgr.c` during SMU initialization, table transfer, and cleanup.

## Dependencies
The declarations require kernel integer types, `struct amdgpu_bo`, and `struct pp_hwmgr` from surrounding includes. The table IDs and table count must match the Vega10 SMU9 firmware interface used by the C file.

## Integration Points
The hwmgr and SMU manager exchange table state through `struct vega10_smumgr`. The exported feature helpers allow Vega10 hwmgr code to request SMC feature changes without knowing mailbox message details.

## Risks
The fixed `MAX_SMU_TABLE` bound must remain aligned with the entries initialized in the implementation. This header defines generic names such as `struct smu_table_entry`, so including it alongside other Vega SMU manager headers with identical structure names in the same translation unit would conflict.

## Test/Build Signals
Successful compilation of `vega10_smumgr.c` is the primary signal. Additional coverage comes from builds that include callers of the exported feature helpers and from static checks that all initialized table indices are below `MAX_SMU_TABLE`.
