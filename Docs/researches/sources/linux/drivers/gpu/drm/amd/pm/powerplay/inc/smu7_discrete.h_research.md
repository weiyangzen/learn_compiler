# Research: sources/linux/drivers/gpu/drm/amd/pm/powerplay/inc/smu7_discrete.h

## Purpose
This header defines the base packed SMC ABI for SMU7 discrete GPUs. It contains soft registers, DPM level tables, voltage rails, graphics/memory/link/ACPI/ULV/UVD/external clock state, MC register programming, fan policy, and fuse calibration data.

## Important APIs/Data Structures
Important types include `SMU7_SoftRegisters`, `SMU7_Discrete_VoltageLevel`, `SMU7_Discrete_GraphicsLevel`, `SMU7_Discrete_MemoryLevel`, `SMU7_Discrete_LinkLevel`, `SMU7_Discrete_ACPILevel`, `SMU7_Discrete_Ulv`, `SMU7_Discrete_DpmTable`, `SMU7_Discrete_MCRegisters`, `SMU7_Discrete_FanTable`, and `SMU7_Discrete_PmFuses`. `SMU7_Discrete_DpmTable` is the central firmware configuration table and includes PID controllers, SMIO masks, voltage level arrays, DPM level arrays, boot levels, intervals, thermal limits, SVI2/GPIO fields, power limits, FPS thresholds, DTE coefficients, boot voltages, and low-SCLK interrupt threshold.

## Control Flow
The file has no functions. Firmware control is described through tables: the host driver initializes packed configuration structures and firmware uses them to run DPM controllers, voltage transitions, thermal throttling, ACPI behavior, and memory controller programming.

## Dependencies
It includes `smu7.h` for common SMU7 limits and controller definitions. The file uses unconditional 1-byte packing. It relies on SMU7 maximum level macros for array dimensions and on the surrounding build for fixed-width integer typedefs.

## Integration Points
The table integrates graphics SCLK, memory MCLK, PCIe, UVD, VCE, ACP, and SAMU clock policy with voltage rails and thermal/power limits. MC register tables connect memory DPM levels to register programming. Fuse fields feed BAPM, TDC, fan, leakage, and VID calibration.

## Risks
This base header uses older field names such as `UpH`, `DownH`, and `LowSclkInterruptT`, which differ from later generation variants. It is packed ABI data, so padding and reserved fields are significant. Several commented-out fields show historical layout pressure; restoring or removing them would alter firmware expectations.

## Test/Build Signals
Build signals include successful resolution of `smu7.h` constants and no duplicate SMU7 type definitions. Runtime signals include successful DPM table upload, correct voltage rail selection, memory register set application, fan table behavior, and stable AC/DC/thermal GPIO handling.
