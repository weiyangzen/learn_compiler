# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu74.h

## Purpose
This header defines common packed SMU74 ABI definitions for discrete GPUs. It extends the SMU7-style common model with exponential calibration constants, DPM limits, DTE dimensions, scoreboards, soft registers, firmware header table offsets, clock-gating masks, voltage-regulator encodings, clock-stretcher and AVFS/VFT tables, and additional AVFS margin/vdroop structures.

## Important APIs/Data Structures
Key types include `SMU74_PIDController`, `SMU7_LocalDpmScoreboard`, packed `SMU_VoltageLevel`, `SMU7_VoltageScoreboard`, `SMU7_PowerScoreboard`, `SMU7_ThermalScoreboard`, `SMU74_SoftRegisters`, `SMU74_Firmware_Header`, `SMU_ClockStretcherDataTable`, `VFT_TABLE_t`, `AVFS_Margin_t`, `GB_VDROOP_TABLE_t`, `AVFS_CksOff_Gbv_t`, `AVFS_meanNsigma_t`, and `AVFS_Sclk_Offset_t`. Macros cover DPM feature masks, handshake disables, clock-gating bit ranges, `VRCONF_*`, and clock-stretcher fields.

## Control Flow
No code executes here. The control model is firmware table orchestration: soft registers expose current masks and activity averages; scoreboards describe DPM controller state; firmware header offsets tell the driver where firmware expects DPM, fan, CAC, fuse, VFT, and AVFS tables.

## Dependencies
It depends on fixed-width integer definitions from the surrounding build and unconditionally sets 1-byte packing while the ABI structs are declared. It defines `SMU__DGPU_ONLY`, so discrete-only DTE constants are active. Discrete table structures are provided by `smu74_discrete.h`.

## Integration Points
The firmware header integrates the host with DPM, fan, CAC, MC, fuse, globals, clock stretcher, VFT, AVFS, AVFS CKS-off GBV, mean/sigma, and SCLK offset tables. Clock-gating masks integrate system and graphics block gating policy. Voltage-regulator masks integrate rail programming in DPM tables.

## Risks
The header shares many names with SMU72/73/75 headers, making mixed inclusion fragile. `SMU7_FIRMWARE_HEADER_LOCATION` is reused for SMU74, so callers must understand the generation context. Packed bit-field voltage encodings and AVFS dimensions are firmware ABI sensitive. Exponential constants and vdroop tables are calibration data, so accidental changes can affect power/thermal behavior.

## Test/Build Signals
Build success should show no cross-generation duplicate definitions and correct use of `VFT_TABLE_DEFINED`. Runtime signals include valid firmware header parsing, accepted AVFS/VFT table addresses, accurate soft-register masks, and stable thermal/power behavior under DPM transitions.
