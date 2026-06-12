# Research: sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.h

## Purpose

This header exposes the Navi10-family PPT setup entry point and defines hard-coded UMD pstate/profile clock constants used by the Navi10 SMU11 power-management implementation.

## Important APIs/Data Structures

- `navi10_set_ppt_funcs(struct smu_context *smu)` is the single exported function. It lets the SMU device-selection code install Navi10-specific `pptable_funcs` and mapping tables.
- `NAVI10_PEAK_SCLK_*`, `NAVI14_UMD_PSTATE_PEAK_*`, and `NAVI12_UMD_PSTATE_PEAK_GFXCLK` provide SKU-specific peak graphics clock targets.
- `NAVI10_UMD_PSTATE_PROFILING_*` and `NAVI14_UMD_PSTATE_PROFILING_*` define standard/profiling UMD pstate clocks for gfx, soc, memory, video, and display clocks.
- `NAVI10_VOLTAGE_SCALE` defines the conversion scale used when emitting and editing Navi10 OverDrive VDDC curve voltages.

## Control Flow

The header has no executable flow. `navi10_ppt.c` consumes these constants while populating UMD pstate tables and formatting or validating OverDrive voltage-curve values. External code calls `navi10_set_ppt_funcs()` after identifying a supported Navi10-family SMU11 ASIC.

## Dependencies

The declaration relies on `struct smu_context` being visible to the including translation unit. The constants must stay consistent with `navi10_ppt.c` assumptions and with the clock/voltage units used by the SMU11 firmware tables.

## Integration Points

This file is included by `navi10_ppt.c` and by any SMU platform dispatch code that needs the `navi10_set_ppt_funcs()` prototype. The UMD pstate constants feed user-visible power-profile behavior through the SMU pstate table.

## Risks

The constants encode ASIC and SKU policy in the header. Incorrect peak or profiling values can expose misleading or unstable UMD pstate targets, and changing `NAVI10_VOLTAGE_SCALE` without matching firmware table semantics would corrupt displayed or committed OverDrive curve voltages. The header does not validate SKU matching; that logic is entirely in the `.c` file.

## Test/Build Signals

Build signals are successful compilation of `navi10_ppt.c` and any platform selector using `navi10_set_ppt_funcs()`. Runtime signals are correct UMD pstate min/standard/peak values in power-management sysfs/debug output for Navi10, Navi12, and Navi14 SKUs, and correctly scaled OD VDDC curve values.
