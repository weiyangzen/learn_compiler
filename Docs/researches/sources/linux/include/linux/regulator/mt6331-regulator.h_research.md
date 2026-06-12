# Research: sources/linux/include/linux/regulator/mt6331-regulator.h

## Purpose
This header defines regulator IDs for the MediaTek MT6331 PMIC.

## Important APIs/Data Structures
The enum separates buck IDs (`VDVFS11` through `VIO18`) and LDO IDs for oscillator, audio, camera, memory, SIM, USB, SRAM, RTC, and digital rails. `MT6331_ID_VREG_MAX` is the count sentinel.

## Control Flow
There is no local control flow. The provider driver uses the enum to align descriptor arrays and register regulators.

## Dependencies
The header has no includes and exports constants only.

## Integration Points
It integrates MT6331 regulator descriptors, platform match data, and consumer supply mappings.

## Risks
Changing enum order would break descriptor indexing. The mix of buck and LDO IDs requires provider tables to keep rail type and ID aligned.

## Test/Build Signals
Build signals include MT6331 regulator driver compilation. Runtime signals include correct registration of all buck/LDO rails and consumer lookup by supply name.
