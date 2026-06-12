# Research: sources/linux/drivers/regulator/hi6421v530-regulator.c

## Purpose
This driver registers the Hi6421V530 subset of LDO regulators: LDO3, LDO9, LDO11, LDO15, and LDO16. It provides voltage-table selection and ECO idle-mode support on top of the Hi6421 PMIC regmap exposed by the parent device.

## Important APIs/Data Structures
`struct hi6421v530_regulator_info` embeds `struct regulator_desc rdesc` and an ECO `mode_mask`. `HI6421V530_LDO()` defines each descriptor with `volt_table`, `vsel_reg`, `enable_reg`, `enable_mask`, enable time, and off/on delay. `hi6421v530_ldo_ops` combines regmap enable/disable and selector helpers with local mode callbacks.

## Control Flow
Probe reads `struct hi6421_pmic` from the parent device, loops over `hi6421v530_regulator_info`, and registers each regulator with the parent regmap. `get_mode()` reads the enable register and returns `REGULATOR_MODE_IDLE` when the mode mask is set. `set_mode()` maps NORMAL to zero and IDLE to the descriptor-specific mask.

## Dependencies
The driver depends on `linux/mfd/hi6421-pmic.h`, platform ID `"hi6421v530-regulator"`, the parent regmap, and OF regulator nodes named after the LDO identifiers.

## Integration Points
The parent PMIC creates this platform device and owns register access. Regulator consumers see standard voltage operations through the core helper APIs; board DT supplies constraints under the `"regulators"` node.

## Risks
`regmap_read()` and `regmap_update_bits()` return values in the mode callbacks are ignored, so bus failures can appear as normal mode changes. Only five known LDOs are represented, so missing rails are intentional but easy to confuse with incomplete registration.

## Test/Build Signals
Compile signals include successful platform driver registration and PMIC header availability. Runtime validation should confirm five regulators register, voltage selectors match the three tables, ECO bits toggle as expected, and parent regmap failures are visible through enable/voltage operations even if mode callbacks suppress them.
