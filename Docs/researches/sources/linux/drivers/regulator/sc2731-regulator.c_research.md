# Research: sources/linux/drivers/regulator/sc2731-regulator.c

## Purpose
This file implements the Spreadtrum SC2731 regulator platform driver. It exposes 17 linear regulators, including CPU/RF bucks and camera, storage, USB, connectivity, and SRAM LDOs, using a regmap from the parent PMIC.

## Important APIs and Data Structures
`enum sc2731_regulator_id` identifies each rail. `SC2731_REGU_LINEAR` builds `struct regulator_desc` entries with voltage ranges, enable registers, inverted enable semantics, and VSEL masks. `sc2731_regu_linear_ops` is a generic regmap-backed ops table for enable, disable, status, voltage listing, and voltage selector access.

## Control Flow
`sc2731_regulator_probe()` obtains the parent regmap, writes the unlock value to `SC2731_PWR_WR_PROT`, and then registers every descriptor in the static `regulators` array. Each regulator uses `enable_is_inverted = true` and `enable_val = 0`, so the regulator framework clears the PD bit to enable the rail.

## Dependencies
The driver depends on platform devices, parent regmap access through `dev_get_regmap()`, OF regulator matching, and the regulator framework. The parent PMIC must expose the register map and instantiate the platform device named `sc27xx-regulator`.

## Integration Points
Device-tree child regulator names correspond to macro names like `BUCK_CPU0`, `LDO_CAMA0`, and `LDO_USB33`. The integration boundary is simple: parent PMIC supplies regmap, this driver unlocks regulator writes, and consumers use regulator-core operations against the registered descriptors.

## Risks
The one-time unlock write is required before registration; failure aborts all regulators. The driver assumes the write-protection state remains unlocked or that future regulator writes do not need repeated unlocking. Inverted enable semantics are easy to regress if descriptors are copied to new rails. There is no interrupt/error-status support.

## Test and Build Signals
Build should validate the driver with Spreadtrum PMIC regmap support. Runtime testing should confirm the unlock register write succeeds, every descriptor registers, enable operations clear the correct power-down bits, disable operations set them, and voltage selector masks produce the expected ranges for 9-bit buck and 7/8-bit LDO fields.
