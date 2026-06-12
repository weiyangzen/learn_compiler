# Research: sources/linux/include/linux/regulator/mt6323-regulator.h

## Purpose
This header defines regulator IDs for the MediaTek MT6323 PMIC.

## Important APIs/Data Structures
The enum lists buck and LDO regulator IDs such as `VPROC`, `VSYS`, `VPA`, connectivity/camera/SIM/USB rails, and `MT6323_ID_RG_MAX`. `MT6323_MAX_REGULATOR` maps to the sentinel.

## Control Flow
There are no functions. The MT6323 regulator driver uses these constants to index descriptor tables and expose regulators to the core.

## Dependencies
The header is standalone and exports enum and macro constants.

## Integration Points
It integrates MT6323 regulator descriptors, Device Tree match data, and consumer supply names through stable numeric IDs.

## Risks
The explicit `MT6323_ID_VIO28 = 9` creates a fixed numbering gap/ordering contract. Descriptor arrays must preserve the same layout.

## Test/Build Signals
Build signals include MT6323 driver compilation. Runtime signals include expected regulator count and correct mapping for camera, SIM, USB, and core rails.
