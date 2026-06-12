# Research: sources/linux/include/linux/regulator/mt6397-regulator.h

## Purpose
This header defines regulator IDs and two regulator identifier constants for the MediaTek MT6397 PMIC.

## Important APIs/Data Structures
The enum lists CPU, SRAM, core, GPU, DRM, IO, oscillator, analog, camera, USB, memory-card, general-purpose, and vibrator rails, ending with `MT6397_ID_RG_MAX`. `MT6397_MAX_REGULATOR` maps to the sentinel. `MT6397_REGULATOR_ID97` and `MT6397_REGULATOR_ID91` define additional PMIC ID constants.

## Control Flow
There are no functions. The provider driver maps enum IDs to descriptors and uses ID constants where hardware identification is needed.

## Dependencies
The header is standalone.

## Integration Points
It integrates MT6397 PMIC regulator descriptors, MFD match data, and regulator core registration.

## Risks
Explicit `MT6397_ID_VIO18 = 7` fixes enum numbering and must align with descriptors. The extra ID constants must not be confused with regulator indexes.

## Test/Build Signals
Build signals include MT6397 driver compilation. Runtime signals include expected regulator count, hardware ID matching, and correct rail control.
