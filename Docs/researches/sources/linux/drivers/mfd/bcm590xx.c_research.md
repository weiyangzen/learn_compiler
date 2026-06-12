# Research: sources/linux/drivers/mfd/bcm590xx.c

## Purpose
Implements the Broadcom BCM59054/BCM59056 PMU MFD parent. It manages primary and secondary I2C addresses, validates PMU identity/revision, and registers regulator children.

## Important APIs/Data Structures
- `bcm590xx_devs[]` creates the `bcm590xx-vregs` child.
- `bcm590xx_regmap_config_pri` and `_sec` define cached 8-bit regmaps for the PMU's two register banks.
- `bcm590xx_names[]` maps PMU IDs to log strings.
- `bcm590xx_parse_version()` reads PMU ID and revision, validates compatible match data, and stores digital/analog revisions.

## Control Flow
Probe allocates state, reads expected PMU ID from OF match data, initializes the primary regmap, creates a dummy I2C client at primary address OR `BIT(2)` for the secondary address, initializes the secondary regmap, validates ID/revision, and registers the regulator child. On failure after dummy-client creation, it unregisters the secondary client.

## Dependencies
Depends on I2C, regmap I2C, MFD core, OF matching, and BCM590xx public header definitions.

## Integration Points
The regulator child uses parent data containing both primary and secondary regmaps. Dual-address handling is hidden from child drivers.

## Risks
The secondary dummy I2C client lifetime is manually handled only on probe error; devm does not own it. A compatible/PMU ID mismatch aborts probe. The driver has no IRQ or broader child support in this file.

## Test/Build Signals
Build with BCM590xx MFD and regulator support. Runtime signals include primary/secondary regmap initialization, correct ID/revision parsing, child regulator probe, and clean error unwind when secondary address creation fails.
