# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/vega20_smumgr.h

## Purpose
This header declares the Vega20 private SMU table backend and exported SMU11 helper APIs used by the legacy PowerPlay Vega20 implementation.

## Important APIs/Data Structures
- `struct smu_table_entry` records version, size, MC address, CPU pointer, and BO handle for each SMU table.
- `struct smu_table_array` uses SMU11 `TABLE_COUNT` as the number of entries.
- `struct vega20_smumgr` is the backend stored in `hwmgr->smu_backend`.
- Feature mask macros split/combine 64-bit SMU feature masks into low and high 32-bit values.
- Prototypes cover feature enable/query, activity-monitor coefficient get/set, PPTable driver-address programming, and SMC RAM-running detection.

## Control Flow
No runtime control flow is present. The header defines data layout and public function signatures that `vega20_smumgr.c` implements.

## Dependencies
It includes `hwmgr.h` and `smu11_driver_if.h`, tying table IDs and table count to the SMU11 firmware interface. AMDGPU BO and hwmgr types are expected through included PowerPlay/driver headers.

## Integration Points
Vega20 hwmgr and related PowerPlay code can call the declared helpers without depending on MP1 mailbox register details. The private table backend lets the SMU manager share VRAM table metadata across initialization, table transfer, and finalization.

## Risks
The generic `struct smu_table_entry` and `struct smu_table_array` names overlap with other Vega SMU headers and should not be included together in one C file. Changes to SMU11 `TABLE_COUNT` or table IDs require synchronized allocation and cleanup updates in the implementation.

## Test/Build Signals
Successful compilation of `vega20_smumgr.c` and all callers of the exported helpers validates the declarations. Static review should verify every table index used by Vega20 is within `TABLE_COUNT` and every exported prototype has a matching implementation.
