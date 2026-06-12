# Research: sources/linux/include/linux/regulator/mt6332-regulator.h

## Purpose
This header defines regulator IDs for the MediaTek MT6332 PMIC.

## Important APIs/Data Structures
The enum lists buck IDs such as `VDRAM`, `VDVFS2`, `VPA`, RF rails, and `VSBST`, followed by LDO IDs such as `VAUXB32`, `VBIF28`, `VDIG18`, `VSRAM_DVFS2`, and `VUSB33`. `MT6332_ID_VREG_MAX` is the sentinel.

## Control Flow
There are no functions. The regulator provider maps these IDs to descriptors during registration.

## Dependencies
The header is standalone and exports enum constants.

## Integration Points
It integrates MT6332 PMIC regulator tables with the regulator core and platform/DT match data.

## Risks
The enum order is a table-indexing contract. Wrong mapping can expose the wrong rail to a consumer or apply wrong constraints.

## Test/Build Signals
Build signals include MT6332 provider compilation. Runtime signals include expected registration count and correct buck/LDO supply behavior.
