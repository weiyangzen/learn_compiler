# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu74_discrete.h

## Purpose
This header defines the discrete SMU74 SMC table ABI. It adds SCLK PLL/FCW programming structures and generation-specific DPM, fan, fuse, PM status, CU power-gating, DIDT, and AVFS/vdroop structures on top of `smu74.h`.

## Important APIs/Data Structures
Important clock structures are `sclkFcwRange_t` and `SMU_SclkSetting`, used inside `SMU74_Discrete_GraphicsLevel` and `SMU74_Discrete_ACPILevel`. The central `SMU74_Discrete_DpmTable` combines PID controllers, VR/SMIO tables, BAPM VID arrays, graphics/memory/link/UVD/VCE/ACP/SAMU levels, display watermark matrix, DTE coefficients, clock-stretcher/CKS tables, `SclkFcwRangeTable`, and BTC/AVFS GB vdroop data. Runtime structures include `SMU7_MclkDpmScoreboard`, `SMU7_VddGfxScoreboard`, `SMU7_BapmScoreboard`, `SMU74_Discrete_PmFuses`, `SMU7_Discrete_Pm_Status_Table`, and `SMU7_GfxCuPgScoreboard`.

## Control Flow
There is no direct control flow. Driver code programs table fields such as boot levels, intervals, thermal limits, FCW ranges, vdroop coefficients, and DIDT masks; firmware consumes those fields to drive SCLK/MCLK/PCIe DPM, voltage changes, fan behavior, CU power gating, and telemetry.

## Dependencies
It includes `smu74.h` for common constants, PID/scoreboard support, packed voltage encoding, clock-stretcher, CKS, and AVFS types. It assumes 1-byte packing and relies on SMU74 maximum level constants and DTE dimensions.

## Integration Points
Integration points include PLL range programming, memory timing, fan table policy, package power and BAPM tables, VDDGFX state save/restore registers, display watermark selection, CU power gating, DIDT masks, CAC collection, and PM status logging.

## Risks
The structure layout is dense and firmware-facing, especially `SMU74_Discrete_DpmTable`. SCLK FCW, PLL range, vdroop, and AVFS fields are calibration-sensitive. Several generic `SMU7_*` names overlap with other generation headers. `CAC_ACC_NW_NUM_OF_SIGNALS` is conditional on `SMU__DGPU_ONLY`; if macro context changes, CAC structures can fail to compile.

## Test/Build Signals
Build should validate all AVFS/vdroop types from `smu74.h` are visible before this header is parsed. Runtime signals include SCLK PLL changes succeeding, DPM levels matching requested boot/current states, VDDGFX save registers restoring correctly, PM status counters accumulating, and CU power-gating controls behaving as expected.
