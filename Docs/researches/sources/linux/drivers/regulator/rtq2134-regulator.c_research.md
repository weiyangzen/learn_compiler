# Research: sources/linux/drivers/regulator/rtq2134-regulator.c

## Purpose
This file implements an I2C regulator driver for the Richtek RTQ2134 three-buck PMIC. It exposes three buck regulators with linear-range voltages, mode control, ramp delay, suspend configuration, active discharge, and error flag reporting.

## Important APIs/Data Structures
- `struct rtq2134_regulator_desc` embeds `struct regulator_desc` and adds proprietary mode, suspend, and DVS control register metadata.
- `rtq2134_regulator_descs[]` is built by `RTQ2134_BUCK_DESC()` for buck1, buck2, and buck3.
- `rtq2134_buck_ops` contains normal, suspend, ramp, active-discharge, and error operations.
- `rtq2134_buck_of_parse_cb()` applies per-regulator `richtek,use-vsel-dvs` and `richtek,uv-shutdown`.

## Control Flow
Probe initializes an I2C regmap and registers each of the three static buck descriptors. During regulator OF parsing, each buck selects whether DVS is controlled by VSEL or DVS0 and chooses UV shutdown versus hiccup behavior. Runtime mode and suspend mode update the descriptor-specific FCCM bits; suspend voltage writes the DVS1 selector.

## Dependencies
The driver depends on I2C, regmap, OF regulator child parsing, regulator linear-range helpers, and regulator core. It binds to `richtek,rtq2134`.

## Integration Points
Device tree uses a `regulators` child with `buck1`, `buck2`, and `buck3`. Per-buck Richtek properties configure DVS source and UV fault behavior. Standard regulator mode values map AUTO to normal and FCCM to fast.

## Risks
There is no device ID or vendor validation. The access callback is named `rtq2134_is_accissible_reg`, but functionally filters the register window. Error flags read latched records and do not clear them. The ramp table includes zero entries, so unsupported table positions must be handled correctly by the regulator core.

## Test/Build Signals
Build with I2C, regmap, OF regulator, and regulator support. Runtime tests should confirm all three bucks register, per-buck OF parse callbacks write DVS and UV behavior, suspend voltage/mode use DVS1 registers, ramp selection works with sparse table values, and error flags map chip OT plus buck UV/OV records.
