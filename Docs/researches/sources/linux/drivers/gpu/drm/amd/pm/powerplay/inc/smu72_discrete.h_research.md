# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu72_discrete.h

## Purpose
This header defines the discrete-GPU SMU72 table layout layered on top of `smu72.h`. It describes graphics, memory, PCIe, ACPI, ULV, UVD, external clock, MC timing, fan, fuse, logging, CAC, PM status, and discrete runtime scoreboard structures used to configure and observe SMU72 DPM behavior.

## Important APIs/Data Structures
The central structure is `SMU72_Discrete_DpmTable`, which contains PID controllers, `VRConfig`, SMIO masks/tables, voltage table counts and VID arrays, DPM level counts, thermal GPIO policy, state arrays, boot levels, timing intervals, BAPM/DTE tables, boot voltage, clock-stretcher settings, and lookup tables. Per-level types include `SMU72_Discrete_GraphicsLevel`, `SMU72_Discrete_MemoryLevel`, `SMU72_Discrete_LinkLevel`, `SMU72_Discrete_UvdLevel`, and `SMU72_Discrete_ExtClkLevel`. Runtime/telemetry types include `SMU7_MclkDpmScoreboard`, `SMU7_UlvScoreboard`, `SMU7_VddGfxScoreboard`, `SMU7_TdcLimitScoreboard`, `SMU7_PkgPwrLimitScoreboard`, `SMU7_BapmScoreboard`, `SMU7_AcpiScoreboard`, and PM/CAC tables.

## Control Flow
Control is declarative. The host supplies voltage rails, clock levels, boot defaults, thermal thresholds, and policy tables; firmware reads those tables and advances DPM, voltage, memory-switch, ULV, and package-current scoreboards.

## Dependencies
It includes `smu72.h` for level counts, shared scoreboards, PID controllers, `SMU_VoltageLevel`, clock-stretcher types, and DTE dimensions. Packing is conditional on `SMC_MICROCODE`. The file assumes SMU72 macro names for all array bounds.

## Integration Points
This is the generation-specific payload for SMC DPM table upload. It integrates voltage control through `VRConfig`, `SMIO_Table`, BAPM VID tables, and `BootVoltage`; clock selection through graphics/memory/link/UVD/VCE/ACP/SAMU arrays; telemetry through CAC and PM status tables; and memory timing through MC register and MC arb timing tables.

## Risks
The file reuses generic `SMIO_Pattern`, `SMIO_Table`, and several `SMU7_*` type names, so multiple generation headers cannot be freely included together. DPM counts must not exceed fixed table dimensions. `VddgfxSavedRegisters` embeds specific register snapshots in an ABI structure. Several `FIXME` CAC constants are explicitly marked as needing updates, which signals calibration risk.

## Test/Build Signals
Compilation should verify all referenced SMU72 constants and shared types resolve. Useful runtime signals are valid SMC table size, successful VDDGFX entry/exit, clean memory DPM switching with VBI counters not escalating, package power limit enforcement, and sane PM status accumulation.
