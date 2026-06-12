# Research: sources/linux/include/linux/regulator/s2dos05.h

## Purpose
This header defines the Samsung S2DOS05 PMIC regulator register map and regulator characteristics. It gives the regulator driver symbolic names for device registers, regulator IDs, IRQ masks, voltage selector ranges, enable masks, ramp delay, and enable timing.

## Important APIs/data structures
`enum S2DOS05_reg` names registers from `S2DOS05_REG_DEV_ID` to `S2DOS05_REG_IRQ`, including gaps for hardware offsets. `enum S2DOS05_regulators` names LDO1-LDO4 and BUCK1. Macros define IRQ bits, minimum voltages, selector steps, VSEL masks, enable masks, `S2DOS05_RAMP_DELAY`, enable times, and voltage-count macros.

## Control flow
The header is declarative. Driver flow typically maps a regulator ID to a config register, uses the enable mask to toggle `S2DOS05_REG_EN`, uses VSEL masks to calculate voltages, and uses IRQ masks for status handling.

## Dependencies
It uses `BIT()` but does not include a header that defines it directly in this file, so includers must already have the usual Linux bit macro context. No regulator core types are declared here.

## Integration points
It integrates with the S2DOS05 regulator driver, regmap access, interrupt handling, and regulator framework descriptor setup. The min/step/count constants feed voltage tables and selector-to-microvolt calculations.

## Risks
Voltage and enable masks are hardware-sensitive. Misusing the LDO and BUCK selector widths can generate invalid voltages, while bad enable masks can toggle the wrong rail. The register enum contains explicit offsets, so inserting members without preserving offsets would break access.

## Test/build signals
Signals include successful compilation of the S2DOS05 driver, probe-time register reads, regulator enable/disable tests, voltage selector validation, IRQ handling tests for thermal/over-current cases, and boot testing on boards using the PMIC.
