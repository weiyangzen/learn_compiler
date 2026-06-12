# Research: sources/linux/drivers/base/regmap/regmap-mdio.c

## Purpose

This file exposes MDIO clause 22 and clause 45 register spaces through regmap. It converts regmap register numbers into MDIO transactions and chooses the correct bus implementation from the requested register width.

## Important APIs and Data Structures

- Bus variants:
  - `regmap_mdio_c22_bus`
  - `regmap_mdio_c45_bus`
- Accessors:
  - `regmap_mdio_c22_read()`
  - `regmap_mdio_c22_write()`
  - `regmap_mdio_c45_read()`
  - `regmap_mdio_c45_write()`
- Public initializers:
  - `__regmap_init_mdio()`
  - `__devm_regmap_init_mdio()`
- Register encoding constants:
  - `REGNUM_C22_MASK`
  - `REGNUM_C45_MASK`
  - clause-45 device-address split via `REGMAP_MDIO_C45_DEVAD_SHIFT` and `REGMAP_MDIO_C45_REGNUM_MASK`

## Control Flow

Initialization inspects the regmap config:

- `reg_bits == 5` and `val_bits == 16` selects clause 22.
- `reg_bits == 21` and `val_bits == 16` selects clause 45.
- Any other format returns `-EOPNOTSUPP`.

The clause 22 callbacks validate that only the 5-bit register number is used, perform `mdiodev_read()` or `mdiodev_write()`, and mask read values to 16 bits.

The clause 45 callbacks validate the combined 21-bit encoded register, split the upper 5 bits into `devad`, mask the lower 16 bits into the actual register number, and then call `mdiodev_c45_read()` or `mdiodev_c45_write()`.

## Dependencies

- Linux MDIO framework for `struct mdio_device` and clause 22/45 read-write helpers.
- Regmap core for initialization and lock/caching behavior.

## Integration Points

- Lets PHY-related or MDIO-managed devices reuse regmap facilities instead of open-coding clause 22/45 transactions.
- Encodes clause-45 addressing in the reg number rather than introducing an extra abstraction layer.

## Risks

- The register-number encoding for clause 45 is easy to misuse; callers must pack the device address and register number exactly as the public MDIO regmap API expects.
- Only 16-bit values are supported, matching MDIO semantics but limiting reuse for devices with larger logical registers.
- This backend only supports single-register accesses and relies on the regmap core for any higher-level sequencing.

## Test and Build Signals

- No dedicated tests appear in this file.
- Build coverage is simple and mostly format-selection oriented.
- Integration confidence depends on MDIO clients using the correct clause-specific register encoding.
