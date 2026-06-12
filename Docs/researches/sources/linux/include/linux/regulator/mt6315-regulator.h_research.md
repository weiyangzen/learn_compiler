# Research: sources/linux/include/linux/regulator/mt6315-regulator.h

## Purpose
This header defines MT6315 regulator IDs, PMIC variant constants, and register addresses/protection keys used by the MT6315 regulator driver.

## Important APIs/Data Structures
It defines variant constants `MT6315_RP`, `MT6315_PP`, and `MT6315_SP`; buck IDs `MT6315_VBUCK1` through `MT6315_VBUCK4`; register address macros for top and buck debug/control registers; and protection key values.

## Control Flow
There are no functions. The driver uses the ID enum for descriptors and the address/key macros to unlock or inspect protected buck register blocks.

## Dependencies
The header has no includes and exports constants only.

## Integration Points
It integrates the MT6315 regulator provider with regmap register definitions and PMIC variant handling.

## Risks
Register addresses and protection keys must match silicon documentation. Wrong constants can prevent protected writes or alter the wrong buck register.

## Test/Build Signals
Build signals include MT6315 driver compilation. Runtime signals include successful protected-register access and registration/control of four buck regulators.
