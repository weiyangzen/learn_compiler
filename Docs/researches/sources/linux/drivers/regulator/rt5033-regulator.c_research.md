# Research: sources/linux/drivers/regulator/rt5033-regulator.c

## Purpose
This file registers regulator outputs for the Richtek RT5033 PMIC through a platform child of the RT5033 MFD. It exposes BUCK, LDO, and SAFE_LDO regulators.

## Important APIs/Data Structures
- `rt5033_buck_ranges[]` and `rt5033_ldo_ranges[]` encode piecewise voltage tables with fixed high-end 3.0 V selectors.
- `rt5033_buck_ops` provides regmap enable/disable/status, linear-range voltage list, and selector get/set.
- `rt5033_safe_ldo_ops` provides only enable/disable/status and a fixed voltage list.
- `rt5033_supported_regulators[]` maps RT5033 IDs to descriptor fields and MFD register constants.

## Control Flow
Probe fetches `struct rt5033_dev` from the parent, fills a regulator config using the parent device and regmap, then iterates over the descriptor array and registers every regulator. The descriptor array index is the RT5033 regulator ID.

## Dependencies
The file depends on `linux/mfd/rt5033.h` and `linux/mfd/rt5033-private.h` for register IDs, masks, and voltage constants. It also depends on platform MFD instantiation, OF regulator matching, regmap, and regulator core.

## Integration Points
The platform ID is `rt5033-regulator`. Regulator child nodes match `BUCK`, `LDO`, and `SAFE_LDO` under a `regulators` node. The MFD parent owns device communication and provides the shared regmap.

## Risks
SAFE_LDO has one fixed voltage and no selector register; constraints attempting voltage changes should be rejected by the regulator core. The BUCK and LDO share `rt5033_buck_ops`, so naming is slightly misleading but functionally appropriate. Probe fails on the first rail that cannot be registered.

## Test/Build Signals
Build with RT5033 MFD and regulator support. Runtime signals are successful registration of three regulators and correct voltage listing across both linear-range tables, especially the fixed 3.0 V selector plateau.
