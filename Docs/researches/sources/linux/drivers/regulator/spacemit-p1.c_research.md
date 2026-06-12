# Research: sources/linux/drivers/regulator/spacemit-p1.c

## Purpose
This file implements the regulator subdriver for regulators in the SpacemiT P1 PMIC. It registers six bucks, four analog LDOs, and seven digital LDOs using a regmap owned by the parent PMIC.

## Important APIs and Data Structures
`enum p1_regulator_id` assigns IDs for all 17 rails. `p1_regulator_ops` uses standard regmap voltage selector, enable, disable, status, and voltage-time helpers. `p1_buck_ranges` and `p1_ldo_ranges` define non-identical linear ranges for buck and LDO selectors. Descriptor macros compute enable and VSEL register offsets from base offsets and rail numbers.

## Control Flow
`p1_regulator_probe()` sets `config.dev` to the parent device so the regulator core can use the parent PMIC's regmap, then loops over `p1_regulator_desc` and registers each descriptor. There is no per-rail probe-time setup beyond descriptor registration.

## Dependencies
The driver depends on the platform bus, regulator framework, regmap access through the parent PMIC, and OF child nodes under `regulators`. It uses Linux linear-range helpers for voltage listing and mapping.

## Integration Points
The platform driver name and alias are `spacemit-p1-regulator`. Parent PMIC integration is through the platform device and parent regmap. Regulator consumers bind to names such as `buck1`, `aldo1`, and `dldo7`, with supply names such as `vin1`, `aldoin`, `dldoin1`, and `dldoin2`.

## Risks
The driver assumes the parent regmap will be discovered by the regulator framework because it does not put a regmap in `config`. Register offsets are macro-derived, so an incorrect base offset affects a whole regulator group. Selectors reserved for sleep/disable are included in voltage ranges, so suspend semantics need board-level care.

## Test and Build Signals
Build should compile with platform, OF, regulator, and parent PMIC support. Runtime testing should ensure all 17 rails register, parent regmap lookup works, buck and LDO selector ranges produce expected voltages, enable bits use bit 0 at the computed enable registers, and supply names line up with board constraints.
