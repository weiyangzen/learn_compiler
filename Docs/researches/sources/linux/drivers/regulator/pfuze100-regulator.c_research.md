# Research: sources/linux/drivers/regulator/pfuze100-regulator.c

## Purpose
This I2C driver supports Freescale/NXP PFUZE100, PFUZE200, PFUZE3000, and PFUZE3001 PMIC regulator variants. It selects the correct regulator table per chip, parses regulator child nodes, handles switcher voltage-table differences, optionally allows switcher disable, and can register a power-off-prepare handler.

## Important APIs/Data Structures
`struct pfuze_regulator` wraps `struct regulator_desc` with standby register/mask metadata and a switcher flag. `struct pfuze_chip` tracks chip ID, flags, regmap, descriptor copies, registered regulators, and the active variant table. Static descriptor tables define PFUZE100, PFUZE200, PFUZE3000, and PFUZE3001 regulator sets. Separate `of_regulator_match` arrays map each variant's child node names to init data and OF nodes.

## Control Flow
`pfuze100_regulator_probe()` determines chip ID from OF or I2C ID, initializes regmap, validates identity, chooses the variant regulator table and high-range switcher checks, copies descriptors, parses the `regulators` child node, adjusts switcher voltage ranges based on live register high bits, optionally swaps switcher ops to support disable, then registers each regulator. If `fsl,pmic-stby-poweroff` is present, it registers a sys-off power-off-prepare callback that programs standby/off modes.

## Dependencies
The driver depends on I2C, regmap, regulator core, OF regulator matching, reboot/sys-off handling, and public PFUZE regulator IDs from `linux/regulator/pfuze100.h`. It also supports legacy I2C ID matching when no OF node is present.

## Integration Points
OF compatibles include `fsl,pfuze100`, `fsl,pfuze200`, `fsl,pfuze3000`, and `fsl,pfuze3001`. Regulator child nodes must live under `regulators` and match the variant-specific names. Optional boolean properties `fsl,pfuze-support-disable-sw` and `fsl,pmic-stby-poweroff` alter switcher disable behavior and power-off preparation.

## Risks
`pfuze_matches` is a file-global pointer, so multiple devices probing concurrently could race or cross-reference match data. Some macro initializers repeat fields, such as `PFUZE100_COIN_REG` repeating `.id`. Switcher disable behavior is gated by a compatibility flag because old DTBs may depend on switchers not being disabled. The power-off-prepare path is PFUZE100-only and writes many registers without checking individual update return values.

## Test/Build Signals
Build with I2C, OF, REGMAP, REGULATOR, and SYS_OFF support. Runtime checks should cover all four chip IDs, parsing each variant's regulator node set, high-range switcher adjustment based on register state, optional switcher disable behavior, ramp-delay programming by chip type, and sys-off registration only for PFUZE100.
