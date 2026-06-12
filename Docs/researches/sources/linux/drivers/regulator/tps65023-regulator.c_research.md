# Research: sources/linux/drivers/regulator/tps65023-regulator.c

## Purpose
This file implements an I2C regulator driver for TPS65020, TPS65021, and TPS65023 PMICs. It registers three DCDC regulators and two LDO regulators with variant-specific voltage tables and core-regulator assignment.

## Important APIs and Data Structures
- `struct tps_pmic` stores registered regulator devices, selected driver data, and regmap.
- `struct tps_driver_data` selects the descriptor array and identifies which DCDC is software-adjustable as the core regulator.
- Descriptor macros `TPS65023_REGULATOR_DCDC()` and `TPS65023_REGULATOR_LDO()` encode voltage tables, enable masks, vsel registers, OF names, and DCDC apply-bit behavior.
- `tps65023_dcdc_ops` restricts voltage read/write to the variant's core DCDC, while LDO ops are fully table-backed.

## Control Flow
`tps_65023_probe()` gets I2C ID driver data, allocates state, initializes an I2C regmap, prepares common regulator config, and registers all five descriptors from the selected variant table. Platform data, if present, supplies per-regulator init data. After registration, it clears the `CORE_ADJ` bit in `CON_CTRL2` to enable I2C voltage control.

For DCDC voltage access, fixed DCDC rails report selector `0` and reject selector changes. Only the selected core DCDC uses the generic regmap voltage selector helpers and GO apply bit.

## Dependencies
- I2C and regmap for register access.
- Regulator framework and optional OF matching.
- I2C IDs supply variant driver data; OF match data is present but probe reads the I2C ID path for `driver_data`.

## Integration Points
- I2C IDs and OF compatibles cover `ti,tps65020`, `ti,tps65021`, and `ti,tps65023`.
- Regulator child names are `VDCDC1`, `VDCDC2`, `VDCDC3`, `LDO1`, and `LDO2` under a `regulators` node.
- Board init data can be passed as an array matching descriptor order.

## Risks
- Probe depends on `i2c_client_get_device_id()` data; OF-only instantiation must still have a matching I2C ID entry.
- Fixed DCDC rails expose voltage tables with one entry and reject set operations, so consumers must not expect all DCDCs to be adjustable.
- LDO masks for LDO2 occupy upper bits of `LDO_CTRL`; generic helpers must preserve bit alignment through descriptor mask semantics.

## Test and Build Signals
- Build with I2C, regmap, OF, and regulator support.
- Probe tests should cover all three PMIC IDs and successful registration of five regulators.
- Runtime tests should confirm only the variant's core DCDC accepts voltage changes.
- Register tests should verify `CON_CTRL2_CORE_ADJ` is cleared after probe.
