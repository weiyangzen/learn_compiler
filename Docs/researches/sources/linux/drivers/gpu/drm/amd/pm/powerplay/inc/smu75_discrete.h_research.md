# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu75_discrete.h

## Purpose
This header defines the discrete SMU75 SMC table ABI. It extends common SMU75 definitions with FCW-based SCLK/MCLK settings, DPM tables, fan tables, fuse data, power-sharing scoreboards, AutoWattMan status, CU power-gating controls, DIDT masks, and AVFS/vdroop payloads.

## Important APIs/Data Structures
The main structure is `SMU75_Discrete_DpmTable`, which contains PID controllers, VR/SMIO tables, BAPM VID arrays, graphics/memory/link/UVD/VCE/ACP/SAMU levels, display watermark matrix, boot levels, thermal and power thresholds, DTE tables, clock-stretcher/CKS data, SCLK FCW ranges, and BTC/AVFS fuse tables. Important per-level structures include `SMU75_Discrete_GraphicsLevel`, with optional SCKS stretch threshold VIDs, and `SMU75_Discrete_MemoryLevel`, with memory FCW/postdiv fields. Runtime types include `SMU7_PkgPwrLimitScoreboard`, `SMU75_Discrete_PmFuses`, `SMU7_Discrete_Pm_Status_Table`, `SMU7_Discrete_AutoWattMan_Status_Table`, and `SMU7_GfxCuPgScoreboard`.

## Control Flow
There is no executable code. Firmware control is table-driven: DPM levels and PLL fields define available performance states; scoreboards and status tables record memory switch, power limit, BAPM, VDDGFX, AutoWattMan, and CU power-gating state as firmware runs.

## Dependencies
It includes `smu75.h` and uses its constants, packed voltage encoding, SCKS state constants, clock-stretcher/CKS types, AVFS/vdroop types, and DTE dimensions. Layout depends on whether `SMU__FIRMWARE_SCKS_PRESENT__1` is defined in both firmware and driver contexts.

## Integration Points
Integration points include SCLK/MCLK PLL programming, HBM temperature register backup, VBI timeout tracking, VDDGFX register save/restore, package power sharing counters, AutoWattMan status accumulation, CU count limits for AC/DC modes, DIDT block controls, and CAC/PM telemetry.

## Risks
Optional SCKS fields can change graphics level and VFT table layout. `Power_Sharing_t` has a misspelled `EngeryThreshold` field that should not be renamed because it is ABI-visible. The table combines many calibration domains; accidental edits to padding, FCW ranges, or AVFS fuse fields can break firmware consumption. Generic SMU7 names collide with other generation headers.

## Test/Build Signals
Build should confirm `NUM_SCKS_STATE_TYPES` is visible before use in `SMU75_Discrete_GraphicsLevel`. Runtime signals include correct SCLK/MCLK frequency selection, stable VBI/memory switching counters, valid AutoWattMan status, expected package power sharing behavior, and accepted DPM table size by firmware.
