# Research: sources/linux/drivers/regulator/pf530x-regulator.c

## Purpose
This I2C driver supports the NXP PF5300/PF5301/PF5302 single-output PMIC family. It exposes the SW1 regulator with voltage selection, bypass control, status reporting, and error-flag reporting.

## Important APIs/Data Structures
`struct pf530x_chip` contains the regmap and device pointer. `pf530x_reg_desc` describes the single `SW1` voltage regulator, including linear voltage range, enable bits, bypass bits, and status/error callbacks. `pf530x_get_status()` maps PMIC state and sense bits to regulator status, while `pf530x_get_error_flags()` maps interrupt/sense bits to regulator error flags.

## Control Flow
`pf530x_i2c_probe()` allocates chip state, initializes an I2C regmap, validates and logs chip identity through `pf530x_identify()`, obtains regulator init data from the device node, then registers the single regulator. `pf530x_identify()` reads family/device ID, revision, EMREV, and PROGID fields and converts them into a human-readable revision/prog ID string. Regulator operations are direct regmap helper calls except for status and error reporting.

## Dependencies
The file depends on I2C, regmap, regulator core, OF regulator init data, and linear-range helpers. It includes GPIO and delay headers, but this file's executed paths do not use GPIOs or explicit delays.

## Integration Points
Device tree compatible `nxp,pf5300` binds the I2C driver, while the I2C ID table also lists `pf5300`, `pf5301`, and `pf5302`. The regulator init data is read from the PMIC node using `pf530x_reg_desc`, so board constraints attach directly to the single device node rather than a multi-regulator child table.

## Risks
The OF match table only lists `nxp,pf5300`, so PF5301/PF5302 device-tree binding through compatible strings is not represented here despite I2C IDs and identification support. `pf530x_identify()` returns `ret` after an unknown family even though `ret` is zero from the read, which risks accepting an invalid family. The descriptor uses an 8-bit vsel mask with only 141 linear selectors, so selectors above the range must be rejected by regulator mapping.

## Test/Build Signals
Build with I2C, REGMAP, OF, and REGULATOR. Runtime validation should include identity detection for all three chip IDs, single SW1 registration, status transitions across RUN/STANDBY/LP_OFF, error flags for OV/UV/ILIM/thermal conditions, and bypass set/get through `PF530X_SW1_CTRL2`.
