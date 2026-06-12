# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v13_0_7_pptable.h

## Purpose
This header defines the SMU 13.0.7 PowerPlay table layout. It mirrors the SMU 13.0 overdrive/platform metadata pattern while binding the embedded firmware payload to the SMU 13.0.7 driver interface.

## Important APIs/Data Structures
- Revision/version constants: `SMU_13_0_7_TABLE_FORMAT_REVISION`, `SMU_13_0_7_PP_OVERDRIVE_VERSION`, and `SMU_13_0_7_PP_POWERSAVINGCLOCK_VERSION`.
- Platform capability bits for PowerPlay, SBIOS power source, hardware DC, BACO, MACO, and shadow pstate.
- Thermal controller constant `SMU_13_0_7_PP_THERMALCONTROLLER_NAVI21`.
- OD and power-mode enums plus `smu_13_0_7_overdrive_table` and `smu_13_0_7_powerplay_table`.

## Control Flow
There is no executable logic. Board setup code treats this as the binary schema for VBIOS-provided PowerPlay data, copies the embedded `smc_pptable`, and uses the metadata to configure OD limits, power profiles, and platform power-state capabilities.

## Dependencies
- Includes `smu13_driver_if_v13_0_7.h` for SMU 13.0.7 `PPTable_t`.
- Depends on common SMU table setup code to allocate, validate, and transfer the table.

## Integration Points
- Supports SMU 13.0.7 board PPT implementations.
- The overdrive and power-mode arrays feed common sysfs controls.
- Platform caps inform BACO/MACO and power-source policy decisions.

## Risks
- Similar naming/layout to SMU 13.0.0 increases the risk of accidentally using the wrong table header for an ASIC.
- Version constants must match VBIOS table producers; otherwise validation or field interpretation can fail.
- OD setting indexes are numeric ABI fields and should not be renumbered casually.

## Test/Build Signals
- Header inclusion and struct field use provide compile-time coverage.
- Runtime setup should validate table format revision and fail early on mismatched VBIOS data.
