# Research: sources/linux/drivers/media/v4l2-core/v4l2-cci.c

## Purpose

This file provides MIPI Camera Control Interface register helpers on top of regmap. It lets camera sensor drivers read, write, update, and sequence CCI registers with register width and endianness encoded in the register descriptor, and optionally creates I2C regmaps for CCI devices.

## Important APIs/Data Structures

- `cci_read()` reads a CCI register into a `u64`, handling 1-, 2-, 3-, 4-, and 8-byte register widths.
- `cci_write()` serializes a `u64` value into the encoded register width and writes it with `regmap_bulk_write()`.
- `cci_update_bits()` implements read-modify-write with a mask.
- `cci_multi_reg_write()` writes an array of `struct cci_reg_sequence` entries in order.
- `devm_cci_regmap_init_i2c()` is compiled when `CONFIG_V4L2_CCI_I2C` is enabled and creates an 8-bit-value, big-endian-register-address I2C regmap.
- Register descriptors are interpreted through `CCI_REG_LE`, `CCI_REG_WIDTH_BYTES()`, and `CCI_REG_ADDR()` from `<media/v4l2-cci.h>`.

## Control Flow

- Each helper first honors the optional sticky error pointer: if `err` is non-NULL and already negative, the helper returns that error without touching hardware.
- `cci_read()` bulk-reads raw bytes, decodes them with unaligned big- or little-endian helpers based on the `CCI_REG_LE` bit, stores the result in `*val`, and records failures through `err`.
- `cci_write()` validates the encoded width, writes bytes into a stack buffer using the matching endian helper, bulk-writes the bytes, and records any failure.
- `cci_update_bits()` reads the current value, combines preserved and masked bits, and writes the result back.
- `cci_multi_reg_write()` iterates the provided register sequence and stops on the first write failure.
- I2C regmap initialization builds a local `regmap_config` with caller-specified register address bits and managed lifetime through `devm_regmap_init_i2c()`.

## Dependencies

- Linux regmap APIs for bulk reads/writes and device lookup.
- Unaligned endian helpers for 16-, 24-, 32-, and 64-bit values.
- CCI register encoding macros and `struct cci_reg_sequence` from the media CCI header.
- Optional I2C/regmap integration selected by `CONFIG_V4L2_CCI_I2C`, which depends on `I2C` and `REGMAP_I2C`.

## Integration Points

- Camera sensor drivers can chain many CCI operations with a shared `int err` variable so later calls become no-ops after the first failure.
- Register tables use `cci_multi_reg_write()` for deterministic sensor initialization sequences.
- I2C camera drivers use `devm_cci_regmap_init_i2c()` as the standard bridge from I2C clients to CCI helpers.
- Error logging is tied to the regmap device, so failures appear against the sensor device using these helpers.

## Risks

- Register width is encoded in the register argument, not inferred from regmap. Invalid widths produce `-EINVAL`; incorrect widths can silently access the wrong number of bytes if the macro input is wrong.
- Values larger than the encoded width are truncated by the endian write helpers.
- `cci_update_bits()` is not atomic at the bus level; concurrent register access requires higher-level serialization in callers.
- `devm_cci_regmap_init_i2c()` disables regmap locking, so caller or bus-level locking must be sufficient.
- The sticky `err` pattern is convenient but can hide later intended operations during debugging because they are skipped after the first error.

## Test/Build Signals

- Build signal: `CONFIG_V4L2_CCI` builds the core helpers, and `CONFIG_V4L2_CCI_I2C` additionally builds and exports the I2C regmap initializer.
- Runtime signal: read/write failures log the register address and errno through `dev_err()`.
- Functional signal: drivers using 8-, 16-, 24-, 32-, and 64-bit CCI registers should read back expected values with correct endian encoding.
- Table-write signal: initialization sequences should stop at the first failing register and propagate the same errno through the optional `err` pointer.
