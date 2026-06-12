# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/inc/smu_v11_0_pptable.h

## Purpose
This header defines the base SMU 11.0 PowerPlay table format used by Arcturus-style SMU11 code. It wraps the firmware `PPTable_t` with driver-visible metadata for platform capabilities, thermal limits, overdrive limits, and power-saving clocks.

## Important APIs/Data Structures
- `SMU_11_0_TABLE_FORMAT_REVISION` and PowerPlay/OverDrive version constants.
- Platform capability bits for PowerPlay, SBIOS power source, hardware DC, BACO, MACO, and shadow pstate.
- OD enums: `SMU_11_0_ODFEATURE_CAP`, `SMU_11_0_ODFEATURE_ID`, and `SMU_11_0_ODSETTING_ID`.
- Clock enum `SMU_11_0_PPCLOCK_ID`.
- Structs: `smu_11_0_overdrive_table`, `smu_11_0_power_saving_clock_table`, and `smu_11_0_powerplay_table`.

## Control Flow
There is no code flow in the header. Board code obtains a VBIOS PowerPlay table, validates/stores it, copies `smc_pptable` into the driver PPT buffer, and reads capability/thermal fields to configure BACO, fan, DPM, and shutdown behavior.

## Dependencies
- Includes `smu11_driver_if_arcturus.h` for the firmware `PPTable_t` embedded in the table.
- Depends on the common SMU table context and board-specific setup code to allocate and transfer the table.

## Integration Points
- `arcturus_ppt.c` reads `platform_caps`, `thermal_controller_type`, `software_shutdown_temp`, and `smc_pptable`.
- OD and power-saving sections back user-facing overdrive and clock-limit sysfs behavior where supported.
- The embedded SMC PPT is the payload sent to SMU firmware.

## Risks
- VBIOS table layout compatibility is fragile; revision and embedded `PPTable_t` type must match the ASIC.
- Generic code must not confuse this base SMU 11.0 layout with the later 11.0.7 layout.
- Platform capability flags drive hardware power states, so incorrect parsing can expose unsupported BACO/MACO paths.

## Test/Build Signals
- Inclusion by `arcturus_ppt.c` is the local compile signal.
- Runtime setup paths should report PowerPlay table or SMC DPM table revision issues during PPT setup.
