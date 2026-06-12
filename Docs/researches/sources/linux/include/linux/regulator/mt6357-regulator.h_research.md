# Research: sources/linux/include/linux/regulator/mt6357-regulator.h

## Purpose
This header defines regulator IDs for the MediaTek MT6357 PMIC.

## Important APIs/Data Structures
The enum lists buck rails (`VCORE`, `VMODEM`, `VPA`, `VPROC`, `VS1`) and many LDOs for auxiliary, audio, camera, connectivity, DRAM, eFuse, flash, vibrator, IO, memory card, RF, SIM, SRAM, USB, and XO supplies. `MT6357_MAX_REGULATOR` maps to `MT6357_ID_RG_MAX`.

## Control Flow
There are no functions. The MT6357 driver uses the IDs as descriptor indexes and registration identifiers.

## Dependencies
The header is standalone.

## Integration Points
It integrates MT6357 regulator descriptors, MFD/PMIC match data, Device Tree supply names, and regulator core registration.

## Risks
ID order and names must stay synchronized with provider descriptor arrays. Multiple connectivity rails distinguish BT and Wi-Fi variants, so misindexing can power the wrong domain.

## Test/Build Signals
Build signals include MT6357 regulator driver compilation. Runtime signals include expected regulator count and correct control of buck, LDO, SIM, RF, and connectivity rails.
