# Research: sources/linux/drivers/regulator/max77686-regulator.c

## Purpose
This platform driver registers the MAX77686 PMIC regulator set, covering 26 LDOs and 9 buck regulators with suspend modes, GPIO-controlled rails, and DVS buck ramp support.

## Important APIs/data structures
`struct max77686_data` tracks the device, GPIO-controlled regulator bitmap, and per-regulator operating mode. Descriptor macros build LDO, low-voltage LDO, buck, buck1, and DVS buck entries in `regulators[]`. Ops variants handle normal regulators, LDO suspend behavior, buck1 suspend-disable, and buck DVS ramp programming.

## Control flow
`max77686_pmic_probe()` retrieves the parent MFD `max77686_dev`, allocates state, initializes all opmodes to normal, and registers each descriptor against the parent regmap. `max77686_of_parse_cb()` optionally gets `maxim,ena` GPIOs for BUCK8/BUCK9/LDO20-LDO22 and programs GPIO control mode. Enable and suspend callbacks map regulator framework modes to chip opmode fields with different bit shifts for LDOs, BUCK2-4, and other bucks.

## Dependencies
The driver depends on the MAX77686 MFD core and private register header, platform device creation, GPIO descriptors, OF regulator parsing, and regulator regmap helpers.

## Integration points
It binds as platform ID `max77686-pmic`, usually spawned by the MFD parent. Regulator nodes are matched under `voltage-regulators` with names like `LDO1` and `BUCK2`.

## Risks
Opmode fields use different shifts by regulator group; mistakes can disable or low-power the wrong rail behavior. GPIO-control mode replaces normal mode for selected regulators, so missing or misdescribed GPIOs change enable semantics. Suspend callbacks update hardware and cached opmode state, requiring careful resume validation.

## Test/build signals
Build with MAX77686 MFD, GPIO, and regulator support. Runtime signals include 35 regulators registered, optional GPIO-controlled rails entering GPIO control, DVS ramp table writes for BUCK2-4, and suspend mode transitions reflected in enable registers.
