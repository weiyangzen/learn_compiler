# Research: sources/linux/drivers/regulator/pv88060-regulator.h

## Purpose
This header defines the PV88060 register addresses and bit masks used by `pv88060-regulator.c`. It centralizes event, mask, regulator configuration, voltage selector, enable, current-limit, and buck-mode fields.

## Important APIs/Data Structures
The file provides preprocessor constants only. Key groups include EVENT_A and MASK_A/B/C registers, BUCK1/LDO/SW configuration register addresses, event bits `PV88060_E_VDD_FLT` and `PV88060_E_OVER_TEMP`, enable masks for buck/LDO/switch rails, voltage selector masks, current-limit masks, and buck mode values for sleep, auto, and sync.

## Control Flow
There is no executable control flow in this header. Its constants are consumed by descriptor macros, IRQ handling, mode get/set helpers, and probe-time interrupt setup in the C file.

## Dependencies
The header has no includes and depends only on consumers including it in a kernel C context. Its include guard is `__PV88060_REGISTERS_H__`.

## Integration Points
`pv88060-regulator.c` uses these definitions to build regulator descriptors, configure regmap enable/vsel/current fields, mask and clear interrupts, and translate buck mode bits into regulator framework modes.

## Risks
The header defines switch configuration registers through `SW6`, while the C file's max-regulator count and descriptor table disagree. Any register-address typo here would directly affect regmap writes because the C file does not perform chip identification or register-range validation.

## Test/Build Signals
Build signals are successful compilation of the PV88060 regulator driver and absence of undefined register macros. Runtime validation comes indirectly through correct buck/LDO/switch register programming and correct EVENT_A interrupt clearing.
