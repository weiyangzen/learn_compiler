# Research: sources/linux/include/linux/regulator/mt6380-regulator.h

## Purpose
This header defines regulator IDs for the MediaTek MT6380 PMIC.

## Important APIs/Data Structures
The enum lists `MT6380_ID_VCPU`, `VCORE`, `VRF`, `VMLDO`, `VALDO`, `VPHYLDO`, `VDDRLDO`, `VTLDO`, and `MT6380_ID_RG_MAX`. `MT6380_MAX_REGULATOR` maps to the sentinel.

## Control Flow
There are no functions. The MT6380 provider driver uses these constants to index descriptors and register regulator devices.

## Dependencies
The header is standalone.

## Integration Points
It integrates MT6380 regulator descriptor tables with the regulator core and board/DT consumer mappings.

## Risks
The include guard uses lowercase `mt6380` while most related files use uppercase; it still works but is stylistically inconsistent. Enum order must match descriptor arrays.

## Test/Build Signals
Build signals include MT6380 driver compilation. Runtime signals include correct registration and control of CPU, core, RF, PHY, DDR, and analog rails.
