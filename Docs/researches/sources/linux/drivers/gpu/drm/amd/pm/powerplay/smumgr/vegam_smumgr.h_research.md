# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/vegam_smumgr.h

## Purpose
This header defines Vegam SMU manager private data and constants used by the SMU 7.5 PowerPlay implementation.

## Important APIs/Data Structures
- `SMC_RAM_END` defines the SMC SRAM copy boundary used by the implementation.
- DPM tuning shift constants and Vegam tuning values encode graphics, memory, SCLK, and MCLK hysteresis/activity defaults.
- `struct vegam_pt_defaults` stores PowerTune defaults, including SVI/TDC/DTE and BAPM arrays sized by SMU75 constants.
- `struct vegam_range_table` records SCLK transition frequency bounds.
- `struct vegam_smumgr` embeds SMU7 common state and stores protected-mode status, SMU75 DPM/ULV/fuse data, SCLK range tables, PowerTune defaults, and BIF SCLK table values.

## Control Flow
The header has no executable control flow. It provides the structure layout that `vegam_smumgr.c` allocates and populates across firmware startup, table initialization, and runtime update paths.

## Dependencies
It includes `pp_endian.h`, `smu75_discrete.h`, and `smu7_smumgr.h`, binding it to SMU75 firmware structures, endian conversion expectations, and common SMU7 manager state.

## Integration Points
`struct vegam_smumgr` is stored in `hwmgr->smu_backend` and accessed by the Vegam SMU manager. Its fields bridge generic SMU7 lifecycle data with Vegam-specific SCLK range handling, BIF SCLK programming, AVFS/PowerTune data, and SMU75 DPM table construction.

## Risks
The header mirrors firmware-facing layouts and constants, so mismatches with SMU75 firmware headers or table counts can break runtime table uploads. The tuning constants are packed bitfields; modifying shifts or values without checking users can alter DPM behavior globally. The generic include guard name lacks a trailing underscore but is unique enough for this file.

## Test/Build Signals
Successful compilation of `vegam_smumgr.c` is the primary signal. Runtime validation is indirect through successful DPM table population, SCLK range selection, BIF SCLK programming, PowerTune fuse population, and firmware acceptance of uploaded SMU75 tables.
