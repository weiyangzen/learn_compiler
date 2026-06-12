# Research: sources/linux/drivers/regulator/pv88090-regulator.h

## Purpose
This header defines the PV88090 register addresses and bit masks used by `pv88090-regulator.c`. It covers system event/mask registers, buck and LDO control registers, voltage selectors, current-limit fields, mode fields, and voltage range/gain selectors.

## Important APIs/Data Structures
The file exports preprocessor constants only. Major groups include EVENT_A/MASK_A/MASK_B registers, BUCK1-3 CONF registers, LDO1-2 control registers, event bits for VDD fault and over-temperature, enable and voltage masks, buck current-limit masks, mode constants, and range/gain bit positions.

## Control Flow
There is no executable control flow. The C driver consumes these constants during descriptor construction, IRQ setup and clearing, buck mode operations, and BUCK2/BUCK3 voltage-range decoding.

## Dependencies
The header has no direct includes and is protected by `__PV88090_REGISTERS_H__`. It depends on the including C file to provide normal kernel build context.

## Integration Points
`pv88090-regulator.c` uses the register and mask constants in descriptor macros, interrupt handling, and dynamic voltage range logic. The shared `PV88090_REG_BUCK_FOLD_RANGE` and range/gain masks are central to BUCK2/BUCK3 runtime voltage range selection.

## Risks
The header defines `PV88090_REG_LDO3_CONT`, but the C driver only registers two LDOs. Mode masks are separately named per buck but currently have the same values; divergence in future hardware would require C-driver changes. Register constants are not guarded by chip ID verification.

## Test/Build Signals
Build success of `pv88090-regulator.c` confirms macro availability. Runtime evidence comes from correct programming of buck/LDO registers, correct BUCK2/BUCK3 range decoding, and proper EVENT_A fault masking and clearing.
