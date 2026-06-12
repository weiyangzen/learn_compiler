# Research: sources/linux/include/linux/mfd/bcm590xx.h

## Purpose
This header defines the public MFD state and constants for Broadcom BCM590xx PMUs, including chip IDs, revision IDs, primary/secondary regmap types, and register range limits.

## Important APIs/data structures
- PMU ID constants identify BCM59054 and BCM59056 and double as device types.
- Revision constants define known digital/analog revision IDs.
- `enum bcm590xx_regmap_type` distinguishes primary and secondary I2C/regmap spaces.
- `BCM590XX_MAX_REGISTER_PRI` and `BCM590XX_MAX_REGISTER_SEC` bound the primary and secondary register maps.
- `struct bcm590xx` stores device pointer, primary/secondary I2C clients, primary/secondary regmaps, PMU ID, and digital/analog revision bytes.

## Control flow
No functions are declared. The MFD core probes the primary and secondary I2C clients, builds regmaps, reads ID/revision registers, fills `struct bcm590xx`, and child drivers choose the appropriate regmap type.

## Dependencies
The header includes Linux device, I2C, and regmap headers. It integrates with I2C core, regmap, MFD child registration, and PMU-specific child drivers.

## Integration points
Regulator, power, RTC, or GPIO child drivers use `struct bcm590xx` to access the right I2C/regmap channel. Core identification uses `pmu_id` and revision fields for compatible behavior.

## Risks
The PMU has two register spaces; accidentally using primary constants on the secondary regmap, or vice versa, can produce subtle hardware misconfiguration. PMU ID values are also treated as type IDs, so extending chip support must avoid collisions.

## Test/build signals
Build BCM590xx MFD and children. Runtime signals include two successful I2C client/regmap initializations where required, ID/revision reads matching known constants, and no regmap access beyond the primary/secondary max addresses.
