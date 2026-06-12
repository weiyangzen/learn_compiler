# Research: sources/linux/drivers/regulator/rn5t618-regulator.c

## Purpose
This file registers voltage regulators for Ricoh RN5T567, RN5T618, and RC5T619 PMIC variants. It is a platform child driver that consumes the parent MFD's variant and regmap, then exposes the PMIC's DCDC, LDO, and RTC LDO rails through the Linux regulator framework.

## Important APIs/Data Structures
- `REG()` is the central descriptor macro, filling `regulator_desc` fields for enable register, enable mask, voltage selector register, voltage mask, linear voltage range, OF matching, and regulator ID.
- `rn5t618_reg_ops` provides regmap-backed enable, disable, status, selector get/set, and linear voltage listing.
- Variant descriptor arrays are `rn5t567_regulators`, `rn5t618_regulators`, and `rc5t619_regulators`.
- `struct rn5t618` from the MFD parent supplies `variant` and `regmap`.

## Control Flow
`rn5t618_regulator_probe()` reads parent driver data, switches on `rn5t618->variant`, selects the matching descriptor array and count, initializes `config.dev` to the parent device and `config.regmap` to the PMIC regmap, then registers every descriptor with `devm_regulator_register()`. Probe stops on the first registration failure.

## Dependencies
The file depends on `linux/mfd/rn5t618.h` for register and variant constants, platform-device MFD instantiation, OF regulator matching under the `regulators` node, and regmap-backed regulator helpers.

## Integration Points
The driver binds as platform name `rn5t618-regulator`. Each descriptor has `regulators_node = "regulators"` and `of_match` equal to its rail name, so board DT data is expected to place rail constraints under the PMIC's `regulators` child. The parent MFD owns device identification and I2C/SPI transport.

## Risks
Unsupported variants return `-EINVAL`. Voltage ranges are encoded as simple linear ranges; any PMIC revision with non-linear selector holes would need a different descriptor. The driver does not perform chip validation itself, relying on the MFD layer. Registration failures are logged by rail name but no cleanup beyond devm unwind is needed.

## Test/Build Signals
Compile with RN5T618 MFD, regmap, platform, OF, and regulator support. Runtime signals are successful registration of the expected rail count per variant: 11 for RN5T567, 10 for RN5T618, and 17 for RC5T619. Device tree tests should verify named child regulators are matched and constraints apply to the proper selector registers.
