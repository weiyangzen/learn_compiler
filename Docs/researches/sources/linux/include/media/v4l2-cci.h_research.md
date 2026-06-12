# Research: sources/linux/include/media/v4l2-cci.h

## Purpose
Defines MIPI Camera Control Interface register encoding macros and regmap-based read/write helpers.

## Important APIs/Data Structures
- struct cci_reg_sequence stores encoded register address and value for sequence writes.
- CCI_REG8/16/24/32/64 and little-endian variants encode register width and address into u32.
- CCI_REG_WIDTH_BYTES(), CCI_REG_WIDTH(), and CCI_REG_ADDR() decode encoded registers.
- cci_read(), cci_write(), cci_update_bits(), and cci_multi_reg_write() access registers through regmap with optional accumulated error pointer.
- devm_cci_regmap_init_i2c() creates a CCI regmap when CONFIG_V4L2_CCI_I2C is enabled.

## Control Flow
Sensor drivers encode register constants with width macros, initialize a regmap, then use cci_* helpers. If an error pointer is supplied and already nonzero, later operations are skipped, supporting compact init sequences.

## Dependencies
- linux/bitfield.h, bits.h, types.h
- struct regmap and i2c_client forward declarations.
- CONFIG_V4L2_CCI_I2C gates I2C regmap init.

## Integration Points
- Used by camera sensor drivers that share CCI-style register access over I2C/regmap.
- Works with regmap and devm-managed device lifetimes.

## Risks
- Use of CCI_REG# macros is mandatory; raw addresses omit width information.
- cci_update_bits() is read-modify-write and not atomic against other cci_* operations.
- Private flag bits share the high register word and must not collide with width/endian fields.

## Test/Build Signals
Build CCI sensor drivers and validate reads/writes for 8/16/24/32/64-bit registers, endian variants, multi-register sequences, accumulated-error behavior, and regmap init on I2C.
