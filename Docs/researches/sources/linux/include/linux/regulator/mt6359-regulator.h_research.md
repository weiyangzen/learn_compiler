# Research: sources/linux/include/linux/regulator/mt6359-regulator.h

## Purpose
This header defines regulator IDs for the MediaTek MT6359 PMIC.

## Important APIs/Data Structures
The enum lists buck and LDO IDs for VS rails, GPU, modem, VPU, core, PA, processors, SSHUB aliases, audio, SIM, vibrator, RF, USB, SRAM, IO, camera, connectivity, eFuse, XO, UFS, VM18, VBBCK, and more. `MT6359_MAX_REGULATOR` maps to the sentinel.

## Control Flow
There are no functions. The regulator driver uses IDs to index descriptors and expose each rail to the core.

## Dependencies
The header is standalone.

## Integration Points
It integrates MT6359 PMIC descriptors with regulator consumers and platform/DT data. The alias `MT6359_ID_VGPU11_SSHUB = MT6359_ID_VCORE_SSHUB` is an explicit shared-ID integration detail.

## Risks
Aliases and explicit numbering require descriptor tables to be carefully aligned. Connectivity rails have separate BT/Wi-Fi IDs, so misconfiguration can affect subsystem power.

## Test/Build Signals
Build signals include MT6359 regulator driver compilation. Runtime signals include expected rail registration, alias handling, and correct voltage control for CPU/GPU/SRAM rails.
